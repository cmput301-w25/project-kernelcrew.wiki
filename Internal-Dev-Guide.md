Just because googling can be a pain, here's a collection of resources and mini-guides on how to do things. Feel free to add at will. I expect it will get fairly messy, so write for someone who found your section via the table of contents. (Ie. use headers and make explicit references where necessary.)

# Navigation

For some reason this is an abhorrent beast of a mess in Android. I guess the same library is used both for Android Views, and Jetpack Compose. So now the docs are spread out across 2 different languages, 2 different APIs. Furthermore, a lot of the functionality is hidden behind very opinionated interfaces.

Anyways, let this guide light the way. What we have right now is not perfect, but it functions. Feel free to make improvements!

Links:
- [Responsive Navigation](https://developer.android.com/develop/ui/views/layout/build-responsive-navigation)
- [Interact with the `NavGraph` Programatically](https://developer.android.com/guide/navigation/use-graph/programmatic)
- [Navigation testing](https://developer.android.com/guide/navigation/testing)
- [`findNavController`](https://developer.android.com/reference/androidx/navigation/Navigation#findNavController(android.app.Activity,%20int)) -- This is the primary way to get a `NavController` for navigating around
- [`NavController::navigate`](https://developer.android.com/reference/androidx/navigation/NavController#navigate(int)) -- How you actually move around
- [Guide](https://developer.android.com/guide/navigation) -- Not great but full of some gems

## Concepts

See also the [navigation guide concepts list](https://developer.android.com/guide/navigation#types).

There are a few important concepts, not necessarily pertinent only to navigation, but I will mention them here for completeness.

**Activities**: These are sort-of an OS level concept. They represent a "section" of your application code. However, it seems that android now [recommends that most apps only have 1 activity](https://developer.android.com/guide/navigation/design#destination_types),

> In modern Android development, an app consists of a single activity. Activity destinations are therefore best used when interacting with third party activities or as part of [the migration process](https://developer.android.com/guide/navigation/migrate).

Because of this, we have only one activity, `MainActivity`.

**Fragments**: From the perspective of navigation, every navigable target (a page) is a fragment.

**Actions**: TODO

**Navigation Controller**: TODO

**Nav Graph**: The whole app, when decomposed into navigable fragments, forms a graph. This is the navigation graph. You can edit the `res/navigation/nav_graph.xml` file:

![image](https://github.com/user-attachments/assets/40eece23-5065-4acd-9d9c-7d0845e8f344)

---

This tool makes it really easy to add fragments:

Click on "new destination",

![image](https://github.com/user-attachments/assets/9d4e7c78-ba4c-413d-b18b-fb1ac410252e)

Then "create new destination",

![image](https://github.com/user-attachments/assets/39e8b7bf-1f18-4941-876c-6c48e522f612)

Select "Fragment (Blank)" and click "Next",

![image](https://github.com/user-attachments/assets/ba628438-6f7c-4eda-8a91-9e1dc300343d)

And then change the fragment name (following the `PascalCase` style) and then click "Finish".

---

# Icons

Icons are represented as "drawable" resources.

Icons from the material icon must be manually added using the IDE. To do so, navigate to the resource manager panel

![image](https://github.com/user-attachments/assets/71a89b09-5cd9-4c5a-9cfa-637425054cfd)

Then click "+" > "SVG Drawable". In the wizard, the icon can be selected using the "clip art" selector.

> Note: There is a bug in the IDE where sometimes icons won't load. To fix that, remove the `<sdk-path>/icons/material/icons_metadata.txt` file. On Linux/MacOS, `<sdk-path>` should default to `~/Android/sdk`.
See: https://stackoverflow.com/questions/64382564/how-i-fix-nothing-to-show-in-my-vector-asset-in-android-studio

---


# Material UI Elements

[https://github.com/material-components/material-components-android/blob/master/docs/components/Card.md](https://github.com/material-components/material-components-android/blob/master/docs/components/Card.md)

---