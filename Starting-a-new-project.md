* Note: This tutorial assumes you've already successfully installed the blend4web bindings.  If you haven't, please check out the [Developing](https://github.com/mikebelanger/cljs-blend4web#developing.)

#### 1: Basic Project Structure

Like most boot-based clojure projects, you'll have a directory with a build.boot file in its root. So on a *nix system, dial this into your terminal emulator of choice:
```bash
mkdir new-project
cd new-project
touch build.boot
```

Next, let's add a directory for our clojurescript source code.  The code that will eventually control the WebGL scene.

So assuming you're still in ../new-project
```bash
mkdir -p src/new_project
```
* Note the subdir name has swapped the hyphen for an underscore.  This is important as Java has some difficulty with hyphens in its classpath.

While we're looking at this directory, let's add a .cljs file into the src/new_project with the ever-so-creepy `touch` command:

```bash
touch src/new_project/core.cljs
```

Now let's open `core.cljs` in your text editor of choice, and enter this code:
```clojure
(ns new-project.core
  (:require blend4web))

(def m-version (.require js/b4w "version"))

(.log js/console "Using Blend4Web Version" (.version m-version))
```

* Note again how we're using dashes in the namespace.  This is because Java is goofy and likes to overcomplicate our lives.  Just remember, dashes in code, underscores in the directory names that contain that code.

The above code will return the blend4web version in your browser's javascript console. Save that file, close it down.

Let's add another directory for our resources (.blend, .json, .bin, .html, [css optionally]). So assuming we're still in our top directory..
```bash
mkdir resources
```
Let's make an `index.html` which will contain our cljs->blend4web code:
```bash
touch resources/index.html
```

Let's open up index.html in our text editor, and add this:
```html
<!DOCTYPE html>
<html>
<head>
  <script src="main.js"></script>
</head>
<body onload="new_project.core.start('new_project.json');"</script>
  <canvas id="container" width="500" height="500"></canvas>
</body>
</html>
```
Save that, close it down.

At this point, we have our basic project structure.  Here's what the `new-project` directory should look like:
```bash
.
├── build.boot
├── resources
│   └── index.html
└── src
    └── new_project
        └── core.cljs
```
#### 2: Setting Up Blender

Assuming you...
  1. [Have Blender](http://www.blender.org/download)
  2. [Know how to install blender-addons](https://www.blender.org/manual/preferences/addons.html?highlight=addons#header) and therefore downloaded and installed the [blend4web add-on](https://www.blend4web.com/pub/blend4web_addon_16_09_2.zip).
  3. Have ensured [add-on has been enabled](https://www.blender.org/manual/preferences/addons.html?highlight=addons#enabling-and-disabling).
  4. Somewhat comfortable with Blender and its interface.

..then you're ready for basic scene exporting!  Let's make a basic-cube scene.  Fire up Blender with the default cube in the middle.  You should see something like this:
![blender startup screen]:(img/BlenderStartupScreen.png)


#### 3: Build tooling with Boot

Open up build.boot with a text editor, and add this task:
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
