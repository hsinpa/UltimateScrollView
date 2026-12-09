# Ultimate ScrollView

## Introduction

Ultimate ScrollView is a Unity UI scroll view built for long lists.

A normal `ScrollRect` creates one GameObject for every item in the list. Ultimate ScrollView creates GameObjects only for the items near the viewport. When an item scrolls out of view, its GameObject is hidden and kept in a pool. When another item of the same type scrolls into view, that idle GameObject is reused. A list of thousands of items therefore needs only a handful of real UI objects.

It supports three scroll directions: `TopDown`, `LeftRight` and `RightLeft`. A list can mix several item types (several prefabs).

## How to use

### 1. Set up the scene

1. Add `UltimateScrollView` to a GameObject that has a `ScrollRect`, with its viewport and content assigned.
2. For each kind of item, make a prefab with `UltimateSlotObject` and a `CanvasGroup` on its root.
3. Create an `UltimateSlotStat` asset for each prefab (*Tools → UtimateScrollview → SlotStat*). Give it a unique `_id` and point it to the prefab.
4. Create an `UltimateSlotHolder` asset (*Tools → UtimateScrollview → SlotHolder*), add all of the stats to it, and assign it to the scroll view.

### 2. Fill it from code

This example comes from `SampleProject/SampleScript/SimpleScrollTestSet.cs`:

```csharp
using Hsinpa.Ultimate.Scrollview;

public class SimpleScrollTestSet : MonoBehaviour
{
    [SerializeField] UltimateScrollView utimateScrollView;
    [SerializeField] UltimateSlotStat slotType;   // e.g. SPO_Type_1

    void Start()
    {
        utimateScrollView.Setup();

        // Add items. Only data is stored here; no GameObject is created yet.
        for (int i = 0; i < 100; i++)
            utimateScrollView.AppendObject(slotType, "id_" + i);

        // Called every time an item gets a GameObject, either new or reused.
        utimateScrollView.OnSlotCreateEvent += OnSlotCreateEvent;
    }

    private void OnSlotCreateEvent(UltimateSlot slot)
    {
        if (slot.slotStat._id == "type_1")
        {
            var customObject = slot.slotObject.GetComponent<CustomSlotObject>();
            customObject.SetText(slot.custom_id);
            customObject.SetButtonEvent(() => utimateScrollView.RemoveObject(slot.index));
        }
    }

    public void Insert() => utimateScrollView.InsertObject(slotType, 0);
    public void Delete() => utimateScrollView.RemoveObject(0);
}
```

> GameObjects are reused, so always set **all** of their content again in `OnSlotCreateEvent`. Otherwise a reused object still shows the data of the item it last belonged to.

Other useful members:

- `OnLastScrollSlot` fires when the list is scrolled to the end, which is useful for loading more items.
- `FindSlotIndexById(id)` returns the index of the item with that id.
- `CleanUp()` clears the whole list.

The ready-made scene is `SampleProject/Scenes/SampleScene.unity`.

### Inspector settings

| Field | Meaning |
|---|---|
| `space` | Gap between items |
| `statHolder` | The `UltimateSlotHolder` asset |
| `retainObjectNum` | About how many items fit in the viewport |
| `appendObjectNum` | Extra items kept ready on each side of the viewport |
| `directionStat` | `TopDown`, `LeftRight` or `RightLeft` |

## Architecture

The core idea is that **list data and UI objects are kept apart**.

```
UltimateScrollView ── holds ──▶ UltimateSlot (one per item: data only)
        │                              │ borrows while visible
        │ get / return                 ▼
        └──────────▶ UltimatePooling ──▶ UltimateSlotObject (real UI, few of them)
```

- **`UltimateSlot`**: a lightweight record for each item. It stores the item type, your id, its index and its position. Every item has one.
- **`UltimateSlotObject`**: the actual UI GameObject. It is shown or hidden through its `CanvasGroup`, which is cheaper than calling `SetActive`.
- **`UltimatePooling`**: keeps the UI objects grouped by item type. When asked for an object, it returns an idle one, or creates a new one only if none is idle.
- **`UltimateScrollView`**: the controller. On every frame it:
  1. finds which item is at the edge of the viewport (`currentIndex`);
  2. returns the objects of items that are far off screen to the pool;
  3. gives an object from the pool to each item that has come near the screen, then calls `OnSlotCreateEvent`;
  4. pulls the content back with a smooth motion if the user scrolls past the start or the end.
- **`BaseOrientation`** (`TopDown` / `LeftRight` / `RightLeft`): does all of the direction-specific maths, such as where each item goes, so that the controller does not need to know which axis it is scrolling on.
- **`UltimateSlotStat` / `UltimateSlotHolder`**: ScriptableObjects that define the available item types (id, prefab, size).

## Known issues

- **Very fast scrolling** can leave `currentIndex` wrong, so items near the viewport may not appear. The index is searched one step at a time from the previous frame's value.
- **The scrollbar only works for `TopDown`.** The size of the content area is only set on the vertical axis.
- **`UltimateSlotStat.GetSize()`** uses the width for both the width and the height when an explicit size is set. Leave width or height at 0 to read the size from the prefab instead.
- **Item size is fixed per type.** Items whose height changes with their content are not supported.
- **The pool never shrinks.** Hidden objects stay in memory until `CleanUp()` is called.
