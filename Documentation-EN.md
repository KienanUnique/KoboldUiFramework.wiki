# Kobold UI — Documentation

## Table of Contents
- [1) What it is and how it works](#overview)
- [2) Quick start](#quick-start)
- [3) Window services and navigation](#window-services)
- [4) Windows and lifecycle](#windows-lifecycle)
- [5) Controllers](#controllers)
- [6) Views](#views)
- [7) Animations](#animations)
- [8) Collections](#collections)
- [9) Common mistakes](#common-mistakes)

<a name="overview"></a>
## 1) What it is and how it works
Kobold UI is a window system for managing UI windows.

- **Window services** manage the stack and navigation (`OpenWindow`, `CloseWindow`, `CloseToWindow`, `CloseAllWindows`).
- **Windows** are containers that register controllers.
- **Controllers** drive Views and logic.
- **Views** handle visuals and animations.

<a name="quick-start"></a>
## 2) Quick start
Minimal steps:

1) **Install window services**
   - In the scene: `LocalWindowsServiceInstaller` (in SceneContext).
   - In the project: `ProjectWindowsServiceInstaller` (in ProjectContext).
   - `ProjectWindowsServiceInstaller` should be installed in **ProjectContext** (usually a prefab in `Resources`).
   - `LocalWindowsServiceInstaller` — in the **SceneContext** of a specific scene.

2) **Register windows on a Canvas**
   - Scene windows — via a scene installer.
   - Global windows — via a project installer, usually with `DontDestroyOnLoad`.

Example of registering windows in a ScriptableObject installer:
```csharp
[CreateAssetMenu(fileName = nameof(MainMenuUiInstaller), menuName = "YourGame/MainMenuUiInstaller")]
public class MainMenuUiInstaller : ScriptableObjectInstaller
{
    [SerializeField] private Canvas canvas;
    [SerializeField] private MainMenuWindow mainMenuWindow;
    [SerializeField] private SettingsWindow settingsWindow;

    public override void InstallBindings()
    {
        var canvasInstance = Instantiate(canvas);
        Container.BindWindowFromPrefab(canvasInstance, mainMenuWindow);
        Container.BindWindowFromPrefab(canvasInstance, settingsWindow);
    }
}
```

Example of registering global windows in a ScriptableObject installer:
```csharp
[CreateAssetMenu(fileName = nameof(ProjectUiInstaller), menuName = "YourGame/ProjectUiInstaller")]
public class ProjectUiInstaller : ScriptableObjectInstaller
{
    [SerializeField] private Canvas canvas;
    [SerializeField] private LoadingWindow loadingWindow;

    public override void InstallBindings()
    {
        var canvasInstance = Instantiate(canvas);
        DontDestroyOnLoad(canvasInstance);
        Container.BindWindowFromPrefab(canvasInstance, loadingWindow);
    }
}
```

3) **Open the first window**
   - Wherever it is convenient (controller, service, initialization).

Example call:
```csharp
public void ShowMainMenu()
{
    _localWindowsService.OpenWindow<MainMenuWindow>();
}
```

<a name="window-services"></a>
## 3) Window services and navigation
Most commonly used:
- `OpenWindow<T>()`
- `CloseWindow()`
- `CloseToWindow<T>()`
- `CloseAllWindows()`
- `CurrentWindow`
- `IsOpened<T>()`

Actions run sequentially — requests are queued.

For global windows (loading, etc.) use `IProjectWindowsService`.  
The API matches `ILocalWindowsService`.

### Open a window
```csharp
private void OnStartButtonClick()
{
    _localWindowsService.OpenWindow<LevelSelectorWindow>();
}
```
Note: in the sample this is wired via UniRx (`OnClickAsObservable`), but the plugin does not depend on UniRx.

### Close the current window
```csharp
private void OnCancelButtonPressed()
{
    _localWindowsService.CloseWindow();
}
```
Note: in the sample this call comes from a UniRx subscription; you can replace it with standard Unity events.

### Close to a specific window
```csharp
private void OnYesButtonClicked()
{
    _localWindowsService.CloseToWindow<MainMenuWindow>();
}
```
Note: UniRx is used only in the sample for convenient subscriptions.

### Close all windows
```csharp
private void OnResetUiButtonClick()
{
    _localWindowsService.CloseAllWindows();
}
```

`CloseAllWindows` closes windows from top to bottom within the current service scope.

- `onComplete` — called after the operation is finished.
- `useBackLogicIgnorableChecks: true` (default) — stops at the first window marked `IsBackLogicIgnorable = true`.
- `useBackLogicIgnorableChecks: false` — ignores that flag and closes all windows.
- If the stack is empty, the method does nothing.

### Previous window policy
```csharp
_localWindowsService.OpenWindow<SettingsWindow2>(
    previousWindowPolicy: EPreviousWindowPolicy.CloseAfterOpenAndForget
);
```

Policies in short:
- `Default` — if the new window is a popup, the previous one becomes `NonFocused`, otherwise it closes.
- `CloseAndForget` — close and remove the previous window from the stack before opening the new one.
- `CloseAfterOpenAndForget` — open the new window, then close and forget the previous one.

### Check whether a window is already open
```csharp
if (!_localWindowsService.IsOpened<MainMenuWindow>())
    _localWindowsService.OpenWindow<MainMenuWindow>();
```

### Ignoring back logic
If you need to close windows even when `IsBackLogicIgnorable = true`:
```csharp
_localWindowsService.CloseWindow(useBackLogicIgnorableChecks: false);
_localWindowsService.CloseAllWindows(useBackLogicIgnorableChecks: false);
```

<a name="windows-lifecycle"></a>
## 4) Windows and lifecycle
A window registers controllers in `AddControllers()`:

```csharp
public class MainMenuWindow : AWindow
{
    [SerializeField] private MainMenuView mainMenuView;
    [SerializeField] private TitleView titleView;

    protected override void AddControllers()
    {
        AddController<MainMenuController, MainMenuView>(mainMenuView);
        AddController<TitleController, TitleView>(titleView);
    }
}
```

Window fields are configured in the inspector:
- `IsPopup` — affects the behavior of `EPreviousWindowPolicy.Default`.
- `IsBackLogicIgnorable` — can block `CloseWindow()`, `CloseToWindow()`, and `CloseAllWindows()` under default checks.
  `IsBackLogicIgnorable` is used to prevent `CloseWindow()` and `CloseAllWindows()` from closing critical windows.
  Mark key windows with this flag so they are ignored during standard closing.
  Examples of key windows: main menu, gameplay window.

Controller lifecycle:
- `OnOpen()` — called on first open **and** when focus returns.
- `OnClose()` — on close.
- `OnFocusRemove()` — when the window goes to `NonFocused`.

<a name="controllers"></a>
## 5) Controllers
Subscriptions and logic live in `Initialize()`.  
Open-time behavior lives in `OnOpen()`.

```csharp
public override void Initialize()
{
    View.applyButton.OnClickAsObservable().Subscribe(_ => OnApplyButtonClick()).AddTo(View);
    View.closeButton.OnClickAsObservable().Subscribe(_ => OnCloseButtonClick()).AddTo(View);
}

protected override void OnOpen()
{
    ResetSettings();
}
```
Note: UniRx is used only in the sample. In real projects you can use standard `onClick.AddListener`.

<a name="views"></a>
## 6) Views
Views expose public fields that controllers use directly.

```csharp
public class MainMenuView : AUiAnimatedView
{
    public Button startButton;
    public Button settingsButton;
    public Button exitButton;
}
```

```csharp
public class SettingsView : AUiAnimatedView
{
    public Slider musicVolume;
    public Slider soundVolume;
    public Toggle easyModeToggle;

    public Button applyButton;
    public Button cancelButton;
    public Button closeButton;
}
```

### AnimatedEmptyView
`AnimatedEmptyView` is for simple UI elements that only need open/close animations.
This lets you avoid creating separate View/Controller classes and wiring them into a window.

A typical use case is a fade background for popup windows.

Important: for `AnimatedEmptyView` to receive the window lifecycle, it must be added to the
`AnimatedEmptyViews` list on the window (via AutoFill or manually in the inspector).

![](Images/animated_empty_view.jpg)

<a name="animations"></a>
## 7) Animations
Built-in animations:
- `FadeAnimation`
- `ScaleAnimation`
- `SlideAnimation`

Usage through `AUiAnimatedView`:
- Set `openAnimation` and `closeAnimation` in the inspector.
- If animations are not set, the View will simply `SetActive(true/false)`.

Animation settings:
- **Default parameters**  
  Taken from `DefaultAnimationsInstaller` (project-wide).  
  Usually installed in **ProjectContext**.  
  Make sure this installer is set up if you use default settings.
- **Custom parameters**  
  Disable “use default parameters” on a specific animation and set your own values.

### Waiting for animation completion
`_needWaitAnimation` defines whether the animation is treated as part of the window transition:
- `true` — the system waits for the animation to finish before running the next queued action.
- `false` — the transition is considered complete immediately, and the next action may start before the animation ends.

![](Images/animations_parameters_and_links.jpg)

<a name="collections"></a>
## 8) Collections
A collection is a component inside a View.  
You create elements via `Create()`.

### Collection types
- **AUiListCollection** — list without pooling. `Clear()` and `Remove/RemoveAt()` fully destroy elements.
- **AUiPooledCollection** — pool. `ReturnToPool()` hides and returns an element, `Clear()` returns all elements.

### Collection items
A collection item must implement `IUiCollectionView` (usually by inheriting `AUiSimpleCollectionView`).

Basic item methods:
- `Appear()` — show the item.
- `Disappear()` — hide the item (for pooling).
- `Destroy()` — delete the object.

### Virtual methods you can override
- **AUiCollection<TView>.OnCreated(view)** — called when an item is created or retrieved.  
  Default behavior: `SetParent(container)` + `Appear()`.
- **AUiPooledCollection<TView>.OnReturnToPool(view)** — called when returning to the pool (cleanup, etc.).
- **AUiCollectionView.Appear/Disappear** — implemented by the item itself.

### How to use
1) Add the collection component on the View or a child object.  
   The component must live in the window/scene hierarchy that has a Zenject context.
2) In the inspector set:
   - item `prefab`,
   - `collectionContainer` (where to instantiate).
   - ![](Images/collections_links.jpg)
3) In the controller:
   - `collection.Clear()`
   - `collection.Create()` for each item
   - data setup/subscriptions

### Usage example
```csharp
public override void Initialize()
{
    var collection = View.levelItemsCollection;
    collection.Clear();

    foreach (var levelData in _levelProgressionService.Progression)
    {
        var item = collection.Create();
        item.SetLevelData(levelData);
        item.SetSelectionState(false);
        item.OnClick.Subscribe(_ => OnItemClicked(item)).AddTo(View);
    }
}
```
Note: `OnClick` and `Subscribe` are UniRx from the sample. You can replace them with standard events.

Item example:
```csharp
public class LevelItemView : AUiSimpleCollectionView
{
    public IObservable<Unit> OnClick => button.OnClickAsObservable();

    public void SetSelectionState(bool isSelected)
    {
        selectedBackground.SetActive(isSelected);
        unselectedBackground.SetActive(!isSelected);
    }
}
```
Note: `OnClickAsObservable` is UniRx from the sample.

<a name="common-mistakes"></a>
## 9) Common mistakes
- Window services are not installed (no `LocalWindowsServiceInstaller` / `ProjectWindowsServiceInstaller`).
- `DefaultAnimationsInstaller` is not connected while default animation parameters are enabled.
- `CloseWindow()`/`CloseAllWindows()` may do nothing if the top window is marked `IsBackLogicIgnorable`.
- `OnOpen` is called on focus return — do not recreate state unless needed.
