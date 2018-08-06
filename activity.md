> This is a tutorial for **Starter** library **activity** part

## BaseActivity
**BaseActivity** is inherits AppCompatActivity and implements ILife interface.
### Why use BaseActivity
1. Quickly set supportActionBar with back arrow and finish. Source code as below:
```kotlin
fun setSupportActionBar (toolbar: Toolbar?, backEnable: Boolean) {
    super.setSupportActionBar(toolbar)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
        toolbar!!.elevation = getToolbarElevation()
    }
    if (backEnable) {
        supportActionBar!!.setDisplayHomeAsUpEnabled(true)
        supportActionBar!!.setDisplayShowHomeEnabled(true)
    }
}
```
2. Quickly show empty view.
```kotlin
fun showEmptyView(@DrawableRes icon: Int, @StringRes title: Int, @StringRes message: Int, @StringRes button: Int,
                      listener: EmptyView.ActionListener?) {
    // .....
}
```
3. ILife interface make net request more safe.
This works with [SafeCallback]() and [SafeListCallback]()

## ToolbarActivity
A Subclass of BaseActivity with a Toolbar. It has 2 subclasses ToolbarViewPagerActivity and SrlRvActivity.
* ToolbarViewPagerActivity - ViewPager inside.
* SrlRvActivity - SwipeRefreshLayout and RecyclerView inside.

## BaseDragExitActivity
This must work with [Drag-Exit](https://github.com/boybeak/Starter#drag-exit--) library. Add this library in your dependencies like this:
```groovy
implementation 'com.github.boybeak:drag-exit:x.y.z'
```
This activity support **Left Edge Drag Exit Gesture**
It has one subclass [DragExitToolbarActivity](https://github.com/boybeak/Starter/blob/master/starter/src/main/java/com/github/boybeak/starter/activity/DragExitToolbarActivity.kt) with an existing Toolbar supported.