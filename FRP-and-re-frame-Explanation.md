When we talk about Functional Reactive Programming, FRP, we're talking about two
things. React Native's Navigator component is a good example.

This component helps you navigate around the app - it changes scenes for you. To
do that, it remembers where you've come from and where you're going. It uses a
CardStack to do this: each scene in your app acts like a card that gets put in a
stack. To go into the next scene/room, put that scene on the top of the
stack. To go back, take it off.

Naturally, if you click "back," where the Navigator component sends you depends
on where you just were. If you went forward two rooms, and now you click back,
it's not going to send you all the way to home. The Navigator remembers your
history of actions.

Because the Navigator changes its memory, its recorded history, depending on
what you did, we say it has "state." It is stateful. It is as though the
Navigator were saying, "I am the Navigator who went forward three rooms and then
back one," where another Navigator component might say, "I am the Navigator who
went forward one room and then stopped."

That is all right for a Navigator. However, when there are a lot of components,
if they are each changing their behavior based on their past history, it gets
hard to remember what each one will do. This is like human society - you hate
ice cream because it made you sick one time, while I like ice cream. It's hard
to predict what each person will do, because we all have different histories. We
don't want to run sociological experiments inside our web browsers, we just want
them to work!

So, instead of having the Navigator do something different every time we use it,
depending on its history, we want it do the same thing every time. We call this
functional: put the same thing in, get the same thing out, just like a math
function.

We will accomplish that by having something else remember where we've been and where
we've going. For us, that's the app-db, a big map holding a lot of
information. Now the Navigator just has to do what the app-db tells it, and it
can do the same thing every time.

Putting our history there has another great benefit: when the Navigator
remembered all that history, other components couldn't use it. It's like a
person who hasn't written down their memories - no one else knows those
memories. When the history is in the app-db, we can make other components do
different things based on that history.

And so the app-db holds our history, adding to its cardstack when we change rooms.
The Navigator component just changes when the app-db changes. It watches the app-db.

That's the Functional part of our Functional Reactive Programming. What's the
Reactive part?

Well, now we have all our different components watching app-db. If the app-db
says the greeting is "Hello!", but then changes the greeting, the components
watching the app-db to show "Hello!" as the greeting will change too.

However, suppose we have a component that shows whatever the app-db holds for a
farewell: "see you later!" If we change the greeting, now the farewell component
watching the app-db has to check to see if the farewell has changed in the
app-db. If it hasn't, clearly our farewell component will keep showing the same
message. But that checking slows down our web page or app. The farewell
component checks, then reports back ("the farewell message is 'see you later'"),
and the page/scene re-renders.

Every time anything changes, all the components have to check to see if their
piece of the app-db remains the same or has changed. And every time they check,
the page does a kind of mini-refresh. That is slow.

How can we speed this up? That is easy: we would like our components to react
only if their little piece of the app-db has changed. If not, don't check, don't
think, don't do anything. That way, the page doesn't have to re-render for you.

And so we make a bunch of watchers for our app-db. Unlike our components, when
these watchers check the app-db, they won't make the page re-render, because
these watchers don't live on our page/scene. If the app-db has changed, the
watchers will tell our components, and then and only then will the component
make the page re-render.

In other words, we put a layer of helpers in between our components and the
app-db, so the components react appropriately.

And that is the Reactive part of Functional Reactive Programming. FRP is meant
to be easy to think about, by getting all our history in one place, and at the
same time fast, by letting components react (and force the page to re-render)
only when they have to.

There are other good ways to program, and many people build very good apps with
object-oriented, non-reactive programming. But I like this way.