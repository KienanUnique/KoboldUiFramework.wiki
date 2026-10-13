# Стартовый гайд

В этом гайде используется Zenject. Настройка без DI и с VContainer описана в [документации](Documentation-RU#quick-start).

Пример проекта: https://github.com/KienanUnique/KoboldUiStartGuideExample

Установка описана в README основного репозитория: [KoboldUiFramework](https://github.com/KienanUnique/KoboldUiFramework).

## Шаг 0. Установка плагина
Установите [релиз 2.0.0](https://github.com/KienanUnique/KoboldUiFramework/tree/release-2.0.0) через Unity Package Manager:
`https://github.com/KienanUnique/KoboldUiFramework.git#release-2.0.0`.
Установите зависимости из [README](https://github.com/KienanUnique/KoboldUiFramework).
Для Zenject добавьте `KOBOLD_ZENJECT_SUPPORT` в scripting define symbols проекта.

---

## Шаг 1. Создайте скрипты окна
Создайте папку, например `Assets/Scripts/MyFirstWindow`, и добавьте 3 скрипта.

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

## Шаг 2. Создайте prefab Canvas
Создайте prefab Canvas, который будет инстанситься при запуске и станет контейнером для ваших окон.

---

## Шаг 3. Соберите окно и сделайте prefab окна
1) Создайте объект окна (например `MyFirstWindowRoot`) и добавьте:
   - `CanvasGroup`
   - компонент `MyFirstWindow`
2) Внутри окна создайте объект View (например `MyFirstViewRoot`) и добавьте:
   - компонент `MyFirstView`
   - кнопку `Close`
3) В инспекторе:
   - назначьте `closeButton` в `MyFirstView`
   - назначьте `myFirstView` в `MyFirstWindow`
4) Сделайте prefab окна.

<img src="Images/StartGuide/start_guide_1.gif" width="1200" alt="Start guide step 1" />

---

## Шаг 4. Создайте ScriptableObject‑инсталлер для локального UI
Создайте инсталлер и добавьте ссылки на Canvas и prefab окна через инспектор.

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

## Шаг 5. Настройте контекст
В примере используются только локальные окна. `ProjectContext` и инсталлер параметров анимаций не нужны. Добавьте в сцену `SceneContext`, а в его список ScriptableObject-инсталлеров — asset `MyFirstUiInstaller`.

---

## Шаг 6. Проверьте сцену
Оставьте в сцене `EventSystem` и назначьте prefab Canvas и окна в `MyFirstUiInstaller`.

---

## Шаг 7. Откройте окно для проверки
Добавьте простой стартовый класс. На шаге 4 он уже зарегистрирован в инсталлере.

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

## Шаг 8. Запустите сцену
Нажмите Play — окно должно открыться, кнопка **Close** закрывает его.
Проверьте, что в сцене есть `EventSystem`, иначе взаимодействие с UI не будет работать.

<img src="Images/StartGuide/start_guide_5.gif" width="1200" alt="Start guide step 5" />
