# Quick hit list (top → bottom, stop when it fixes)

1. BindingContext on that page
   Make sure the page with the stubborn picker sets its VM:

```csharp
public MyPage(MyViewModel vm)
{
    InitializeComponent();
    BindingContext = vm; // ← not ‘this’
}
```

If two pickers live on a different page (or partials) that correctly set the context, it masks this elsewhere.

2. ItemsSource name mismatch
   Triple-check the exact property name in XAML vs VM (typos/case!).

```xml
<!-- XAML -->
<Picker ItemsSource="{Binding MostUsedSubjects}"
        SelectedItem="{Binding SelectedSubject, Mode=TwoWay}" />
```

```csharp
// VM
public ObservableCollection<string> MostUsedSubjects { get; } = new();
public string? SelectedSubject { get => _selected; set { _selected = value; OnPropertyChanged(); } }
```

If you’re reassigning a **new list** (e.g., `MostUsedSubjects = new(...)`) you must raise `OnPropertyChanged(nameof(MostUsedSubjects))` or, better, mutate the existing `ObservableCollection`.

3. You’re replacing the collection instead of updating it
   If you do LINQ and assign a fresh list, the UI won’t see it without `OnPropertyChanged`. Prefer clearing and refilling:

```csharp
MainThread.BeginInvokeOnMainThread(() =>
{
    MostUsedSubjects.Clear();
    foreach (var s in computed.Take(10))
        MostUsedSubjects.Add(s);
});
```

4. Wrong property bound (SelectedItem vs SelectedIndex vs Text)
   Pick _one_ pattern and stick to it. Most reliable:

- Bind `ItemsSource` to the collection
- Bind `SelectedItem` (TwoWay) to a **matching type**
- Don’t mix `Text` on a `Picker`

5. `ItemDisplayBinding` mismatch
   If the third picker uses a complex type, set display binding:

```xml
<Picker ItemsSource="{Binding MostUsedAuthors}"
        ItemDisplayBinding="{Binding Name}"
        SelectedItem="{Binding SelectedAuthor, Mode=TwoWay}" />
```

…and ensure the VM property type matches (e.g., `Author` object, not string).

6. No `OnPropertyChanged` on the computed property
   If you recompute “most used X” in a method:

```csharp
MostUsedSubjects = new ObservableCollection<string>(Compute());
OnPropertyChanged(nameof(MostUsedSubjects)); // ← easy to forget
```

Again: mutating the existing `ObservableCollection` avoids needing this.

7. Update happening off the UI thread
   If the counts update after a background task or DB call, wrap the UI change:

```csharp
await Task.Run(CalcStuff);
MainThread.BeginInvokeOnMainThread(UpdatePickers);
```

8. One picker bound to the wrong property (copy/paste slip)
   Happens a lot. Example:

```xml
<!-- Works -->
<Picker ItemsSource="{Binding MostUsedAuthors}" ... />
<Picker ItemsSource="{Binding MostUsedSubjects}" ... />

<!-- Broken: accidentally reuses Subjects -->
<Picker ItemsSource="{Binding MostUsedSubjects}" ... />  <!-- should be MostUsedSources -->
```

9. DataTemplate/ContentPresenter swallowing binding errors
   If that third picker sits inside a templated control or a view with its **own** BindingContext, prefix with `Binding Path=` or use x\:Reference to reach the page VM:

```xml
<Picker ItemsSource="{Binding Source={x:Reference PageRoot}, Path=BindingContext.MostUsedSources}" />
```

10. The item type doesn’t compare equal (custom types)
    `SelectedItem` relies on equality. If you’re using custom models, implement `Equals/GetHashCode` or bind to a primitive (e.g., the `Id` or `Name`).

---

## Minimal “known-good” template (drop-in)

**XAML**

```xml
<ContentPage x:Name="PageRoot">
  <VerticalStackLayout>
    <Picker Title="Author"
            ItemsSource="{Binding MostUsedAuthors}"
            SelectedItem="{Binding SelectedAuthor, Mode=TwoWay}" />
    <Picker Title="Subject"
            ItemsSource="{Binding MostUsedSubjects}"
            SelectedItem="{Binding SelectedSubject, Mode=TwoWay}" />
    <Picker Title="Source"
            ItemsSource="{Binding MostUsedSources}"
            SelectedItem="{Binding SelectedSource, Mode=TwoWay}" />
  </VerticalStackLayout>
</ContentPage>
```

**ViewModel**

```csharp
public class AddBookViewModel : INotifyPropertyChanged
{
    public ObservableCollection<string> MostUsedAuthors { get; } = new();
    public ObservableCollection<string> MostUsedSubjects { get; } = new();
    public ObservableCollection<string> MostUsedSources  { get; } = new();

    string? _selectedAuthor, _selectedSubject, _selectedSource;
    public string? SelectedAuthor { get => _selectedAuthor; set { _selectedAuthor = value; OnPropertyChanged(); } }
    public string? SelectedSubject{ get => _selectedSubject; set { _selectedSubject = value; OnPropertyChanged(); } }
    public string? SelectedSource { get => _selectedSource;  set { _selectedSource  = value; OnPropertyChanged(); } }

    public void RefreshFromDb((IEnumerable<string> a, IEnumerable<string> s, IEnumerable<string> so) data)
    {
        MainThread.BeginInvokeOnMainThread(() =>
        {
            MostUsedAuthors.SyncWith(data.a);
            MostUsedSubjects.SyncWith(data.s);
            MostUsedSources.SyncWith(data.so);
        });
    }

    public event PropertyChangedEventHandler? PropertyChanged;
    void OnPropertyChanged([CallerMemberName] string? name = null)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
}

// small helper extension
public static class ObservableExt
{
    public static void SyncWith<T>(this ObservableCollection<T> target, IEnumerable<T> source)
    {
        target.Clear();
        foreach (var item in source) target.Add(item);
    }
}
```
