* Note: This tutorial assumes you've already successfully installed the blend4web bindings.  If you haven't, please check out the [Developing Guide](https://github.com/mikebelanger/cljs-blend4web#developing) *

#### 1: Creating a Project Directory

Like most boot-based projects, you'll have a directory with a build.boot file at the top node. So on a *nix system, dial this into your terminal emulator:
```bash
mkdir new-project
cd new-project
touch build.boot
```

**Add more to this section

#### 2: Build tooling with Boot

Ensure that you add this task to your project's build.boot:
```clojure
(deftask uranium
  "Ensure uranium.js and uranium.js.mem are in target directory.  This is not
  needed to build the package, rather its for any projects using the package."
  []
  ;;uranium.js and uranium.js.mem need to both be in the same subdir as b4w's target html.
  (sift :add-jar {'cljsjs/blend4web #"^*/uranium.js*"}
        :move {#"^*cljsjs/blend4web/common/uranium.js"
               "uranium.js"}
        :to-resource #{#"uranium.js*"}))
```
B4W's engine needs `uranium.js` and `uranium.js.mem` to be in the **same directory** as wherever your project's html file is.  The above task ensures this, so make sure your usual build task includes uranium.  Something like....
```clojure
(deftask save-n-build
  []
  (comp
    (watch)
    (cljs :optimizations :simple)
    (uranium)
    (target)
    (serve :port 8000)))
```
Optionally, you could just move the files into your designated asset directory too.  I'm unsure which approach is less awkward.

