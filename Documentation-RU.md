# Kobold UI — документация

## Оглавление
- [1) Что это и как устроено](#overview)
- [2) Быстрый старт](#quick-start)
- [3) Сервисы окон и навигация](#window-services)
- [4) Окна и жизненный цикл](#windows-lifecycle)
- [5) Контроллеры](#controllers)
- [6) Views](#views)
- [7) Анимации](#animations)
- [8) Коллекции](#collections)
- [9) Частые ошибки](#common-mistakes)

<a name="overview"></a>
## 1) Что это и как устроено
Kobold UI — это оконная система для менеджмента UI‑окон.

- **Сервисы окон** управляют стеком и навигацией (`OpenWindow`, `CloseWindow`, `CloseToWindow`, `CloseAllWindows`).
- **Окна** — контейнеры, которые регистрируют контроллеры.
- **Контроллеры** управляют View и логикой.
- **View** отвечают за визуальную часть и анимации.

<a name="quick-start"></a>
## 2) Быстрый старт
Минимальные шаги:

1) **Поставить сервисы окон**
   - В сцене: `LocalWindowsServiceInstaller` (в SceneContext).
   - В проекте: `ProjectWindowsServiceInstaller` (в ProjectContext).
   - `ProjectWindowsServiceInstaller` должен быть установлен в **ProjectContext** (обычно prefab в `Resources`).
   - `LocalWindowsServiceInstaller` — в **SceneContext** конкретной сцены.

2) **Зарегистрировать окна на Canvas**
   - Сценовые окна — через installer сцены.
   - Глобальные окна — через installer проекта, обычно с `DontDestroyOnLoad`.

Пример регистрации окон в ScriptableObject‑инсталлере:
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

Пример регистрации глобальных окон в ScriptableObject‑инсталлере:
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

3) **Открыть первое окно**
   - В любом удобном для вас месте (контроллер, сервис, инициализация).

Пример вызова:
```csharp
public void ShowMainMenu()
{
    _localWindowsService.OpenWindow<MainMenuWindow>();
}
```

<a name="window-services"></a>
## 3) Сервисы окон и навигация
Чаще всего используются:
- `OpenWindow<T>()`
- `CloseWindow()`
- `CloseToWindow<T>()`
- `CloseAllWindows()`
- `CurrentWindow`
- `IsOpened<T>()`

Действия выполняются последовательно — запросы ставятся в очередь.

Для глобальных окон (loading и т.п.) используйте `IProjectWindowsService`.  
API полностью совпадает с `ILocalWindowsService`.

### Открыть окно
```csharp
private void OnStartButtonClick()
{
    _localWindowsService.OpenWindow<LevelSelectorWindow>();
}
```
Примечание: в sample этот метод подписывается через UniRx (`OnClickAsObservable`), но плагин от UniRx не зависит.

### Закрыть текущее окно
```csharp
private void OnCancelButtonPressed()
{
    _localWindowsService.CloseWindow();
}
```
Примечание: в sample вызов идёт из UniRx‑подписки; можно заменить на обычные Unity‑event’ы.

### Закрыть до конкретного окна
```csharp
private void OnYesButtonClicked()
{
    _localWindowsService.CloseToWindow<MainMenuWindow>();
}
```
Примечание: UniRx используется только в sample для удобства подписок.

### Закрыть все окна
```csharp
private void OnResetUiButtonClick()
{
    _localWindowsService.CloseAllWindows();
}
```

`CloseAllWindows` закрывает окна сверху стека вниз в рамках текущего сервиса.

- `onComplete` — вызывается после завершения операции.
- `useBackLogicIgnorableChecks: true` (по умолчанию) — остановится на первом окне с `IsBackLogicIgnorable = true`.
- `useBackLogicIgnorableChecks: false` — игнорирует этот флаг и закрывает все окна.
- Если стек пуст, метод ничего не делает.

### Политика предыдущего окна
```csharp
_localWindowsService.OpenWindow<SettingsWindow2>(
    previousWindowPolicy: EPreviousWindowPolicy.CloseAfterOpenAndForget
);
```

Коротко про политики:
- `Default` — если новое окно popup, предыдущее становится `NonFocused`, иначе закрывается.
- `CloseAndForget` — закрыть и убрать предыдущее из стека до открытия нового.
- `CloseAfterOpenAndForget` — открыть новое, затем закрыть и забыть предыдущее.

### Проверка, что окно уже открыто
```csharp
if (!_localWindowsService.IsOpened<MainMenuWindow>())
    _localWindowsService.OpenWindow<MainMenuWindow>();
```

### Игнорирование back‑логики
Если нужно закрывать окна, даже когда `IsBackLogicIgnorable = true`:
```csharp
_localWindowsService.CloseWindow(useBackLogicIgnorableChecks: false);
_localWindowsService.CloseAllWindows(useBackLogicIgnorableChecks: false);
```

<a name="windows-lifecycle"></a>
## 4) Окна и жизненный цикл
Окно регистрирует контроллеры в `AddControllers()`:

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

Поля окна настраиваются в инспекторе:
- `IsPopup` — влияет на поведение `EPreviousWindowPolicy.Default`.
- `IsBackLogicIgnorable` — может блокировать `CloseWindow()`, `CloseToWindow()` и `CloseAllWindows()` при стандартных проверках.
  `IsBackLogicIgnorable` нужен, чтобы `CloseWindow()` и `CloseAllWindows()` не закрывали критически важные окна.
  Помечайте ключевые окна этим флагом — тогда они игнорируются при стандартном закрытии.
  Примеры ключевых окон: главное меню, игровое окно.

Жизненный цикл контроллеров:
- `OnOpen()` — вызывается при первом открытии **и** при возврате фокуса.
- `OnClose()` — при закрытии.
- `OnFocusRemove()` — когда окно уходит в `NonFocused`.

<a name="controllers"></a>
## 5) Контроллеры
Подписки и логика — в `Initialize()`.  
Реакция на открытие — в `OnOpen()`.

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
Примечание: UniRx используется только в sample. В реальном проекте можно подписывать кнопки обычным `onClick.AddListener`.

<a name="views"></a>
## 6) Views
View — это публичные поля, которые контроллер использует напрямую.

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
`AnimatedEmptyView` подходит для простых UI‑элементов, которым нужны только анимации открытия/закрытия.
Это позволяет не создавать отдельные View/Controller и не добавлять их в окно.

Типичный пример — fade‑фон для popup‑окон.

Важно: чтобы `AnimatedEmptyView` получал жизненный цикл окна, он должен быть добавлен в список
`AnimatedEmptyViews` у окна (через AutoFill или вручную в инспекторе).

![](Images/animated_empty_view.jpg)

<a name="animations"></a>
## 7) Анимации
Готовые анимации:
- `FadeAnimation`
- `ScaleAnimation`
- `SlideAnimation`

Использование через `AUiAnimatedView`:
- В инспекторе задаются `openAnimation` и `closeAnimation`.
- Если анимации не заданы, View будет просто `SetActive(true/false)`.

Настройки анимаций:
- **Default параметры**  
  Берутся из `DefaultAnimationsInstaller` (единые на проект).  
  Обычно устанавливается в **ProjectContext**.  
  Обязательно подключить этот installer, если используете default.
- **Custom параметры**  
  Выключить “use default parameters” на конкретной анимации и задать свои параметры.

### Ожидание завершения анимации
`_needWaitAnimation` определяет, считается ли анимация частью перехода окна:
- `true` — система ждёт завершения анимации перед следующим действием в очереди.
- `false` — переход считается завершённым сразу, следующее действие может начаться до окончания анимации.

![](Images/animations_parameters_and_links.jpg)

<a name="collections"></a>
## 8) Коллекции
Коллекция — это компонент во View.  
Вы создаете элементы через `Create()`.

### Типы коллекций
- **AUiListCollection** — список без пула. `Clear()` и `Remove/RemoveAt()` удаляют элементы полностью.
- **AUiPooledCollection** — пул. `ReturnToPool()` скрывает элемент и возвращает его в пул, `Clear()` возвращает все.

### Элементы коллекции
Элемент коллекции должен реализовывать `IUiCollectionView` (обычно наследоваться от `AUiSimpleCollectionView`).

Базовые методы элемента:
- `Appear()` — показать элемент.
- `Disappear()` — скрыть элемент (для пула).
- `Destroy()` — удалить объект.

### Виртуальные методы для переопределения
- **AUiCollection<TView>.OnCreated(view)** — вызывается при создании/получении элемента.  
  По умолчанию: `SetParent(container)` + `Appear()`.
- **AUiPooledCollection<TView>.OnReturnToPool(view)** — вызывается при возврате в пул (очистка состояния и т.п.).
- **AUiCollectionView.Appear/Disappear** — реализуются в элементе.

### Как использовать
1) Добавьте компонент коллекции на View или на вложенный объект.  
   Компонент должен находиться в иерархии окна/сцены, где есть Zenject‑контекст.
2) В инспекторе укажите:
   - `prefab` элемента,
   - `collectionContainer` (куда инстансить).
   - ![](Images/collections_links.jpg)
3) В контроллере:
   - `collection.Clear()`
   - `collection.Create()` для каждого элемента
   - настройка данных/подписок

### Пример использования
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
Примечание: `OnClick` и `Subscribe` — это UniRx из sample. Можно заменить на стандартные события.

Пример элемента коллекции:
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
Примечание: `OnClickAsObservable` — UniRx из sample.

<a name="common-mistakes"></a>
## 9) Частые ошибки
- Сервис окон не установлен (нет `LocalWindowsServiceInstaller` / `ProjectWindowsServiceInstaller`).
- Не подключен `DefaultAnimationsInstaller`, но в анимациях включен default.
- `CloseWindow()`/`CloseAllWindows()` могут ничего не сделать, если верхнее окно помечено `IsBackLogicIgnorable`.
- `OnOpen` вызывается и при возврате фокуса — не пересоздавайте данные без нужды.
