# Стартовый гайд

Пример проекта: https://github.com/KienanUnique/KoboldUiStartGuideExample

Установка описана в README основного репозитория: [KoboldUiFramework](https://github.com/KienanUnique/KoboldUiFramework).

## Шаг 0. Установка плагина
Установите Kobold UI в проект. Зависимости предполагаются уже установленными и работающими.
Ссылка на установку: [KoboldUiFramework](https://github.com/KienanUnique/KoboldUiFramework).

---

## Шаг 1. Создайте скрипты окна
Создайте папку, например `Assets/Scripts/MyFirstWindow`, и добавьте 3 скрипта.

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

## Шаг 5. Настройте ProjectContext
В проекте:
1) Создайте/откройте `ProjectContext`.
2) Добавьте инсталлеры:
   - `ProjectWindowsServiceInstaller`
   - `DefaultAnimationsInstaller`

<img src="Images/StartGuide/start_guide_3.gif" width="1200" alt="Start guide step 3" />

---

## Шаг 6. Подключите инсталлеры в SceneContext
В сцене:
1) Добавьте `SceneContext`.
2) В `SceneContext` добавьте:
   - `LocalWindowsServiceInstaller`
   - `MyFirstUiInstaller`

<img src="Images/StartGuide/start_guide_4.gif" width="1200" alt="Start guide step 4" />

---

## Шаг 7. Откройте окно для проверки
Добавьте простой стартовый класс и зарегистрируйте его в инсталлере.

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

Добавьте в `MyFirstUiInstaller`:
```csharp
Container.BindInterfacesTo<MyFirstWindowStarter>().AsSingle().NonLazy();
```

---

## Шаг 8. Запустите сцену
Нажмите Play — окно должно открыться, кнопка **Close** закрывает его.
Проверьте, что в сцене есть `EventSystem`, иначе взаимодействие с UI не будет работать.

<img src="Images/StartGuide/start_guide_5.gif" width="1200" alt="Start guide step 5" />

---

## Дальше
Продолжить с полной документацией: [[Documentation-RU|Документация]].
