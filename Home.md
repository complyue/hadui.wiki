Welcome to the hadui wiki!
---

Impatient to get your hands dirty ? 

Clone then `stack build -exec hadui` the
[demo](https://github.com/complyue/hadui-demo)
, or skip to [Quick Start](QuickStart)

## Typical Usage

Data analysts use a browser to submit scripts (in native Haskell, for
parameters, simple job control etc.) to trigger number crunching in
the backend (a single Haskell process or a swarm of computing nodes),
and to see results plotted back to the browser - more windows opened
to show [Bokeh](https://docs.bokeh.org) figures (this feature yet
under construction).

![hadui-vscode-int-fe](https://user-images.githubusercontent.com/15646573/67581869-558f3f00-f77b-11e9-9e8a-c875a212c80b.png)

Programmers have `hadui-dev` as the default build tool run an ever going
build task in their [HIE](https://github.com/haskell/haskell-ide-engine)
enabled [VSCode](https://code.visualstudio.com) environment, to develop
crunching code in stack projects.

![hadui-vscode-int-be](https://user-images.githubusercontent.com/15646573/67583167-ab64e680-f77d-11e9-8574-4d71fd290a25.png)

## Demo

```shell
git clone https://github.com/complyue/hadui-demo
cd hadui-demo
stack build --exec hadui
```

![hadui-demo-fe](https://user-images.githubusercontent.com/15646573/67366682-88340e80-f5a6-11e9-94b7-ed6c66cf428e.png)
![hadui-demo-be](https://user-images.githubusercontent.com/15646573/67366681-88340e80-f5a6-11e9-99ea-a74e6ec54144.png)

## In the example:
  https://github.com/complyue/hadui-demo/tree/master/hadui

  - the [Rating.hs module](https://github.com/complyue/hadui-demo/blob/master/demo/src/Rating.hs)
    is paired with [rating.html page](https://github.com/complyue/hadui-demo/blob/master/hadui/rating.html) to use state in frontend only.
    ![hadui-rating](https://user-images.githubusercontent.com/15646573/67364542-54ef8080-f5a2-11e9-946f-b4c88cfd8177.png)

  - the [StatefulRating.hs module](https://github.com/complyue/hadui-demo/blob/master/demo/src/StatefulRating.hs)
    is paired with [stateful-rating.html page](https://github.com/complyue/hadui-demo/blob/master/hadui/stateful-rating.html) to use state in backend.
    ![hadui-stateful-rating](https://user-images.githubusercontent.com/15646573/67364543-55881700-f5a2-11e9-9499-10a488e2c818.png)

  - the [updateRank js method](https://github.com/complyue/hadui-demo/blob/master/hadui/hadui-custom.js#L41) is shared by above 2 examples to update UI from Haskell code.
