> This is a tutorial for **Starter** library **activity** part

## BaseActivity
**BaseActivity** is inherits AppCompatActivity and implements ILife interface.
#### Why use BaseActivity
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