This was a beneficial project to undertake, because it will allow me to more easily help with the project, will teach us both about git (which is good not only for collaboration but for individual day-to-day development and which we therefore should use promiscuously and constantly), and will help teach us about making React Native and iOS work on multiple devices, which may be important later when we compile.

After accepting the invitation to collaborate, I went to your project and
clicked on "Clone or download."

I ran `git clone https://github.com/rhiroy/future-app.git`.

Then I tried `react-native run-ios`. This gave an error message: 
=Command 'react-native run-ios' is unrecognized. Did you mean to run this inside a react-native project?"=

`.gitignore` excludes the node modules.

I googled, and then ran `npm i`, which installs all the node modules it finds inside `package.json`.

That took a long time, then I ran `react-native run-ios` again. This worked, but
gave me a red screen.

`.gitignore` excludes the index.ios.js file. So I ran `re-natal use-figwheel`, then
`react-native run-ios`. That took a long time to build.

Finally, then, I got to normal error messages. At least once. And then it just
wouldn't load, even when I attached Figwheel.

Then, `re-natal xcode` and let it build in Xcode.

Still didn't work. Reset content and settings in Simulator, closed Xcode,
simulator, Terminal.

`git remote add futureapp https://github.com/rhiroy/future-app.git`  
`git fetch futureapp`  
`git diff futureapp/master`  

Sadly the diff was too long to read, and unhelpful.

This command is cool because you can compare two specific files.
`git diff master:./ponder/ios/core.cljs futureapp/master:./future_app/ios/core.cljs`

I tried running from xcode, kept getting a network error message or one that
said Xcode couldn't connect to the pid. Restarted computer. Still no love.

I wanted to know if something you changed was causing the problems, or if
sharing projects in general must be done a different way. I pushed my ponder
project, then cloned it into a new directory. Then I installed the modules, ran
`lein clean`, `re-natal use-figwheel`, `react-native run-ios`. I got the weird GET
error, but it vanished when I ran Figwheel.

This is evidence that pushing the repo and then pulling it does not lose
software that re-natal installs. I can think of two remaining possibilities:
some weird hardware thing, and changes you made to Xcode. Occam's Razor points
to the latter.

Later: I was able to clone my repo into your computer and run it. `lein clean`,
then and only then `re-natal use-figwheel`, `react-native run-ios`.

With the same process, I now have the familiar GET error with your repo on my computer,
except Figwheel cannot fix it.