## FAQ

### Why is there a package.json in some libs?
​
For `scss` package imports across shared code and projects.
​
### Why is there a file:libs/scss dependency in root package.json?
​
For convenient shared SASS usage throughout. If you look inside `xplat/web/scss/_variables.scss` you will see `@import '~@workspace/scss/common';` (substitute `workspace` with your name). This allows your web specific shared SASS to consume the entire workspace (**cross platform**) SASS from `libs` easily.
​
### Why is there a references.d.ts file in root of workspace?
​
This allows full intellisense support across rich iOS/Android api's made available via NativeScript in your shared code in `xplat/nativescript`.
​
### Why is nativescript-theme-core in libs?
​
The [nativescript-theme-core](https://github.com/NativeScript/theme/tree/master/app/scss) project was built with a great degree of flexibility in mind. It's just [SASS](https://sass-lang.com/). Therefore we can share a lot of commonly used classes found across NativeScript projects across even our web projects. This really helps provide more consistency in your style approaches across all platform development. Convenient layout classes like `p-5` for a padding of 5 all around or `m-10` for a margin of 10 all around help make things simple and quick while laying out views. Or `p-l-12` for padding-left of 12. Also things like `c-sky` to colorize text a sky blue color or `c-bg-sky` to fill in the background color. There's also `text-left` and `text-right`. The list goes on and on. Have a look at the [scss definitions in depth here](https://github.com/NativeScript/theme/tree/master/app/scss). All the details that would not cross over between web/ios/android, the `xplat` schematic setup takes care of for you out of the box.
​
### When running web app I get a SASS error?
​
You might experience this issue:
​
```
ERROR in ./node_modules/css-loader?{"sourceMap":false,"import":false}!./node_modules/postcss-loader/lib?{"ident":"postcss","sourceMap":false}!./node_modules/sass-loader/lib/loader.js?{"sourceMap":false,"precision":8,"includePaths":[]}!./xplat/web/scss/_index.scss
Module build failed: 
@import '~@[your workspace name]/scss/index';
^
      File to import not found or unreadable: ~@[your workspace name]/scss/index.
```
​
You just need to install root dependencies: `npm install` in the root of your workspace.
