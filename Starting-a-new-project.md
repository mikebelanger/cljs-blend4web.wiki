##### Starting a new project

First, ensure that you add this task to your project's build.boot:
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
B4W's engine needs uranium.js and uranium.js.mem to be in the **same directory** as wherever your project's html file is.  The above task ensures this, so make sure your usual build task includes uranium.  Something like....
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
Optionally, you could just move the files into your asset directory too.  I'm unsure which approach is less awkward.