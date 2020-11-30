> 👉 This is subject to change in the near future

In the following examples, I will be using "NewStore" as the store I'm wanting to add.

First, create a TypeScript file in `src/store/model`. In this example, I'll create a file named `new-store.ts`. At this point, you can copy and paste any of the other stores and change accordingly.

Second, you'll want to add the new store to `src/store/model/index.ts`. This is what it will look like:

```diff
--- a/src/store/model/index.ts
+++ b/src/store/model/index.ts
@@ -48,6 +48,7 @@ import {MicroCenter} from './microcenter';
 import {Mindfactory} from './mindfactory';
 import {Newegg} from './newegg';
 import {NeweggCa} from './newegg-ca';
+import {NewStore} from './new-store';
 import {Notebooksbilliger} from './notebooksbilliger';
 import {Novatech} from './novatech';
 import {Nvidia} from './nvidia';
@@ -123,6 +124,7 @@ export const storeList = new Map([
 	[Mindfactory.name, Mindfactory],
 	[Newegg.name, Newegg],
 	[NeweggCa.name, NeweggCa],
+	[NewStore.name, NewStore],
 	[Notebooksbilliger.name, Notebooksbilliger],
 	[Novatech.name, Novatech],
 	[Nvidia.name, Nvidia],
```

After that, you're pretty much set. If you plan on adding new models or series, you will have to add them to `src/store/model/store.ts`. Here's an example:

```diff
--- a/src/store/model/store.ts
+++ b/src/store/model/store.ts
@@ -23,6 +23,7 @@ export type Brand =
 	| 'kfa2'
 	| 'microsoft'
 	| 'msi'
+	| 'new brand'
 	| 'nvidia'
 	| 'palit'
 	| 'pny'
@@ -37,6 +38,7 @@ export type Series =
 	| '3070'
 	| '3080'
 	| '3090'
+	| 'new series'
 	| 'rx6800'
 	| 'rx6800xt'
 	| 'rx6900xt'
@@ -83,6 +85,7 @@ export type Model =
 	| 'ichill x2'
 	| 'ichill x3'
 	| 'ichill x4'
+	| 'new model'
 	| 'nitro+'
 	| 'nitro oc se'
 	| 'nitro oc'
```

And voila! You're done! If you'd like to contribute to the project, feel free to create a [Pull Request](https://github.com/jef/streetmerchant/compare)! Don't forget to add the store (and brand, model, and series if you added) to the `README.md`.