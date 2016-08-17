### Installing a new component
A second example of installing and using a new component!

Because this particular package is already part of react-native, to use it in our project we just run:
First we run, as before, `npm install react-native-sound --save`.     
Then we run `react-native link react-native-sound`

Then we drag the sound file into our project, like our `images/` folder if we want.  

Next, run `re-natal use-figwheel` again, and restart your packager and simulator with `react-native run-ios` and `lein figwheel ios`.

To get it into our code, we can do something like: 
`(def Audio-player (js/require "react-native-sound"))`

at the top of our file.

Then, to make a new `Audio-player`, we can do something like:  
`(def audio-player (Audio-player. "absolute-path-to-your-sound-file-as-a-string"))`

Because this `Audio-player` is an object constructor, we instantiate a new instance by putting `.` after its name, `Audio-player.`, and then we pass it the arguments. According to [the project repo](https://github.com/zmxv/react-native-sound), we can pass three arguments: a path to the sound file (which must be an absolute path if we don't give it the expected base path), the base path, and third an optional error function which gets called if something goes wrong.

Here we are just giving it the sound file.

Next, we can use our Audio-player:
```
(defn sound-view []
  [view {:style {:flex-direction "column" :margin 80 :align-items "center"}  :justify-content "center"}
   [touchable-highlight {:style {:background-color "#999" :padding 10 :border-radius 5  :justify-content "center"}
                         :on-press #(.play audio-player)}
    [text {:style {:color "white" :text-align "center" :font-weight "bold"}} "Shit We Don't Need"]]])
```

Notice how we use it, in the `:on-press` prop of our button/touchable-highlight.  

The audio-player has a method, a function. In Javascript we would say `audio-player.play()` to call the `play` method. In ClojureScript we have a stylistic preference for calling the method on the object, `(.play audio-player)`. This is purely stylistic, and arguably obscures the fact that we are using an object, not a pure function, and the object contains a method `play` which we are calling here.