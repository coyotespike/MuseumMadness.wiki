### Installing a new component
Here is how to install a new component, and use it. If you start
a new project, you will need to use npm to install it again (it
isn't installed everywhere on your development machine, just in
that folder).

To get the component into your React Native project, run:  
`npm i react-native-swiper --save`

To tell re-natal about it, run:    
`re-natal use-component react-native-swiper`  
Then run `re-natal use-figwheel`.

Then, shut down the terminal which runs your packager, and your Simulator. Re-start it with `react-native run-ios`.

Next, get the Swiper into this particular app by putting this up at the top with the other component defs:  
`(def Swiper (js/require "react-native-swiper"))`

(To be clear, we follow similar steps in JavaScript. You install it with `npm` like above, and then `require` it like we just did with `js/require`.)

Get it ready for use by adapting the Swiper into a Reagent class: 
`(def swiper (r/adapt-react-class Swiper))`

You are now able to use your swiper in a view.
```
(defn swiper-scene []
  [swiper {:style {} :shows-buttons true}
   [view {:style {:flex 1 :justify-content "center" :align-items "center" :background-color "skyblue"}}
    [text {:style {:font-size 30 :font-weight "200" :color "black"}} "hello"]]
   [view {:style {:flex 1 :justify-content "center" :align-items "center" :background-color "steelblue"}}
    [text {:style {:font-size 30 :font-weight "200"}} "How are you?"]]
   [view {:style {:flex 1 :justify-content "center" :align-items "center" :background-color "aquamarine"}}
    [image {:source logo-img
            :style  {:width 80 :height 80 :margin-bottom 30}}]    
    [text {:style {:font-size 30 :font-weight "200"}} "Simple and beautiful"]]])
```





### Miscellaneous notes which you can ignore for now.
You can see how the navigation is updating our app-db by
running "lein figwheel ios" to start a repl, then running (in-ns
'myapp.db). Then, just type in "app-db" and hit enter. After you
switch pages, type "app-db" and hit enter again. You will see
that the :routes value has changed - the vector holds a second
map! This vector is acting as our card-stack, where we throw
rooms on top and then take them off as we navigate.



;;; Everything on the screen is a component. Every component has a render function which returns JavaScript to render.
;;; AppRegistry tells RN which component is root, and is used once in the application.

;;; Any component can have state, and setState.

;;; The parameters of a component are called props.

;;; Actions are like shooting a flare into the sky to alert other parts of your
;;; application that something has changed. User adds a new item to their cart?
;;; Send an ITEM_ADDED_TO_CART action, along with the ID of the item.

;;; title \in header
;;; card-stack, header, \in NavigationExperimental

;;; Navigation components used to store state.
;;; This meant you could not own the state, for tracking or customization.
;;; Now they are more functional, relying on state stored elsewhere.

;;; In JS, reducers are functions that take current state and action, and return a new state.
;;; We use handlers and subs to do this.
;;; We can update the route stack, and also update other states independently.

;;; This is all very Redux-like, which in turn is very re-frame-like.


;;; I can think of navigation in two ways: actually different scenes/rooms, or
;;; changing a scene's attributes like title and contents. Which is easier,
;;; correct, and how to implement?

;;; In re-frame, I wrote entire different pages, usually, and routed to their
;;; names. Could also swap out components. 

;;; It is closer to swapping out. We update the app-db, and the components which
;;; display state are likewise updated.

;;;; In other words, most of the app could live inside app-db! That big map
;;;; would contain {:home-view {:title "Home" :pictures [list of
;;;; pictures]} :away-view {:title "Away" :pictures [other list of pictures]}},
;;;; for instance. We would really have just one scene, but its attributes would
;;;; be changed. However, this tactic would probably get a little clunky. It
;;;; would be a very big map.

;;;; Check out this example.
We don't need to use `{:render-scene #(r/as-element (scene %))}`, because
```
     (case current-key
       :login-route [login-scene]
       :chat-table-route [chat-table-view]
       :chat-route [chat-view]
       [login-scene])))
```
;;;; is actually doing the work of selecting a scene. Remember, a "scene" isn't
;;;; an actual component, that's just what we call the thing whose history
;;;; Navigation remembers for us. Like, a scene is just a view (a view is an
;;;; actual React Native component).

;;;; How do we actually switch out scenes? By swapping out a few subcomponents,
;;;; like title and pictures and whatnot? Or by writing a new view, and
;;;; directing us to that? This example is more like the latter, using our Big
;;;; Atom to manage the current-key, our routing. We could direct ourselves to
;;;; the right key, and hence the right route/scene/view, directly within
;;;; `{:render-scene #(r/as-element (scene %))}.`

;;;; The 'scene' function below is just convenient middleware. The real work is
;;;; happening in the keys, such as :login-route, which are stored in our Big
;;;; Atom app-db. That is how the correct view/scene is selected.

;;;; I had to see it to get it, after I reasoned out what the appropriate options could be.

;; (defn app-root []
;;   (let [nav (subscribe [:nav/state])]
;;     (fn []

;; ;;; In general, NavExp requires navigationState, onNavigate, renderOverlay, and
;; ;;; renderScene props. Here we use the subcomponent cardStack to do all that.
;; ;;; CardStack is a helper function. A card renders the app's content, with a
;; ;;; renderScene prop. A card-stack manages all the cards, with push and pop.

;;       [card-stack {

;;                    :on-navigate-back #(dispatch [:nav/pop nil])

;; ;;; render-overlay: requires a function that returns NavExp header, will pass
;; ;;; into that function the necessary props.

;;                    :render-overlay   #(r/as-element (header %))

;; ;;; Navigation-state must have an index (in app-db).
;;                    :navigation-state @nav
;;                    :style            {:flex 1}

;; ;;; render-scene: similar to render-overlay
;; ;;; It is supposed to wire scene and route together.
;;                    :render-scene #(r/as-element (scene %))}])))


;;; Text supports nesting, styling, and touch handling.
;;; Everything inside uses text layout, not flexbox layout.
;;;; Limited style inheritance to maintain code reusability.
(def text (r/adapt-react-class (.-Text ReactNative)))

;;; The most fundamental component for building a UI, View is a container that
;;; supports layout with flexbox, style, some touch handling, and accessibility
;;; controls. maps directly to the native view equivalent on whatever platform. 
(def view (r/adapt-react-class (.-View ReactNative)))

;;; An Image component can fetch and display images locally and from a network.
;;;; Props: onLayout, onLoad, onLoadEnd/Start, resizeMode, Style, others.
;;;; Methods as well
(def image (r/adapt-react-class (.-Image ReactNative)))
