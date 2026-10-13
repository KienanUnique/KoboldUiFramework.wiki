# Start Guide

This guide uses Zenject. For setup without DI or with VContainer, see [Documentation](Documentation-EN#quick-start).

Example project: https://github.com/KienanUnique/KoboldUiStartGuideExample

Installation is documented in the main repository README: [KoboldUiFramework README](https://github.com/KienanUnique/KoboldUiFramework).

## Step 0. Install the plugin
Install [release 2.0.0](https://github.com/KienanUnique/KoboldUiFramework/tree/release-2.0.0) through Unity Package Manager:
`https://github.com/KienanUnique/KoboldUiFramework.git#release-2.0.0`.
Install the dependencies from the [README](https://github.com/KienanUnique/KoboldUiFramework).
For Zenject, add `KOBOLD_ZENJECT_SUPPORT` to the project's scripting define symbols.

---

## Step 1. Create the window scripts
Create a folder, for example `Assets/Scripts/MyFirstWindow`, and add 3 scripts.

**MyFirstView.cs**
```csharp
using KoboldUi.Element.View;
using UnityEngine;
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
using KoboldUi.Composition;
using KoboldUi.Composition.Zenject;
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
        Container.BindKoboldUi(canvasInstance, WindowScope.Local)
            .RegisterWindow(myFirstWindow)
            .Build();
        Container.BindInterfacesTo<MyFirstWindowStarter>().AsSingle().NonLazy();
    }
}
```

<img src="Images/StartGuide/start_guide_2.gif" width="1200" alt="Start guide step 2" />

---

## Step 5. Configure the context
This example uses only local windows. No `ProjectContext` or animation-default installer is needed. Create a `SceneContext` in the scene and add the `MyFirstUiInstaller` asset to its ScriptableObject installers.

---

## Step 6. Check the scene
Keep an `EventSystem` in the scene and assign the Canvas and window prefabs in `MyFirstUiInstaller`.

---

## Step 7. Open the window for verification
Add a simple starter class. Step 4 already registers it in the installer.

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

---

## Step 8. Run the scene
Press Play — the window should open, and the **Close** button should close it.
Make sure the scene has an `EventSystem`, otherwise UI interactions will not work.

<img src="Images/StartGuide/start_guide_5.gif" width="1200" alt="Start guide step 5" />
