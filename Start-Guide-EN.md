# Start Guide

Example project: https://github.com/KienanUnique/KoboldUiStartGuideExample

Installation is documented in the main repository README: [KoboldUiFramework README](https://github.com/KienanUnique/KoboldUiFramework).

## Step 0. Install the plugin
Install Kobold UI in your project. Dependencies are assumed to be already installed and working.
Installation link: [KoboldUiFramework README](https://github.com/KienanUnique/KoboldUiFramework).

---

## Step 1. Create the window scripts
Create a folder, for example `Assets/Scripts/MyFirstWindow`, and add 3 scripts.

**MyFirstView.cs**
```csharp
using KoboldUi.Element.View;
using UnityEngine.UI;

public class MyFirstView : AUiAnimatedView
{
    [field: SerializeField] public Button CloseButton { get; private set; }
}
```

**MyFirstController.cs**
```csharp
using KoboldUi.Element.Controller;
using KoboldUi.Services.WindowsService;

public class MyFirstController : AUiController<MyFirstView>
{
    private readonly ILocalWindowsService _localWindowsService;

    public MyFirstController(ILocalWindowsService localWindowsService)
    {
        _localWindowsService = localWindowsService;
    }

    public override void Initialize()
    {
        View.CloseButton.onClick.AddListener(OnCloseButtonClick);
    }

    private void OnCloseButtonClick()
    {
        _localWindowsService.CloseWindow();
    }
}
```

**MyFirstWindow.cs**
```csharp
using KoboldUi.Windows;
using UnityEngine;

public class MyFirstWindow : AWindow
{
    [SerializeField] private MyFirstView myFirstView;

    protected override void AddControllers()
    {
        AddController<MyFirstController, MyFirstView>(myFirstView);
    }
}
```

---

## Step 2. Create a Canvas prefab
Create a Canvas prefab that will be instantiated on startup and will serve as the container for your windows.

---

## Step 3. Assemble the window and create a window prefab
1) Create a window object (for example `MyFirstWindowRoot`) and add:
   - `CanvasGroup`
   - `MyFirstWindow` component
2) Inside the window, create a View object (for example `MyFirstViewRoot`) and add:
   - `MyFirstView` component
   - `Close` button
3) In the inspector:
   - assign `closeButton` in `MyFirstView`
   - assign `myFirstView` in `MyFirstWindow`
4) Create a window prefab.

<img src="Images/StartGuide/start_guide_1.gif" width="1200" alt="Start guide step 1" />

---

## Step 4. Create a ScriptableObject installer for local UI
Create an installer and assign the Canvas and window prefab references via the inspector.

**MyFirstUiInstaller.cs**
```csharp
using KoboldUi.Utils;
using UnityEngine;
using Zenject;

[CreateAssetMenu(fileName = nameof(MyFirstUiInstaller), menuName = "YourGame/MyFirstUiInstaller")]
public class MyFirstUiInstaller : ScriptableObjectInstaller
{
    [SerializeField] private Canvas canvas;
    [SerializeField] private MyFirstWindow myFirstWindow;

    public override void InstallBindings()
    {
        var canvasInstance = Instantiate(canvas);
        Container.BindWindowFromPrefab(canvasInstance, myFirstWindow);
    }
}
```

<img src="Images/StartGuide/start_guide_2.gif" width="1200" alt="Start guide step 2" />

---

## Step 5. Configure ProjectContext
In the project:
1) Create/open `ProjectContext`.
2) Add installers:
   - `ProjectWindowsServiceInstaller`
   - `DefaultAnimationsInstaller`

<img src="Images/StartGuide/start_guide_3.gif" width="1200" alt="Start guide step 3" />

---

## Step 6. Attach installers in SceneContext
In the scene:
1) Add `SceneContext`.
2) In `SceneContext` add:
   - `LocalWindowsServiceInstaller`
   - `MyFirstUiInstaller`

<img src="Images/StartGuide/start_guide_4.gif" width="1200" alt="Start guide step 4" />

---

## Step 7. Open the window for verification
Add a simple starter class and register it in the installer.

**MyFirstWindowStarter.cs**
```csharp
using KoboldUi.Services.WindowsService;
using Zenject;

public class MyFirstWindowStarter : IInitializable
{
    private readonly ILocalWindowsService _localWindowsService;

    public MyFirstWindowStarter(ILocalWindowsService localWindowsService)
    {
        _localWindowsService = localWindowsService;
    }

    public void Initialize()
    {
        _localWindowsService.OpenWindow<MyFirstWindow>();
    }
}
```

Add to `MyFirstUiInstaller`:
```csharp
Container.BindInterfacesTo<MyFirstWindowStarter>().AsSingle().NonLazy();
```

---

## Step 8. Run the scene
Press Play — the window should open, and the **Close** button should close it.
Make sure the scene has an `EventSystem`, otherwise UI interactions will not work.

<img src="Images/StartGuide/start_guide_5.gif" width="1200" alt="Start guide step 5" />

---

## Next
Continue with the full documentation: [[Documentation-EN|Documentation index]].
