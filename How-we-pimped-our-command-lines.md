# How we pimped our command line<a id="orgheadline1"></a>

Very simply, we used the basic installation from here:
<https://github.com/robbyrussell/oh-my-zsh>

Then went into the `.zshrc` file, and changed the theme to `agnoster`.

To make `agnoster` theme work with emacs, we downloaded melso LG font, and made it
the default font in Terminal and in Emacs.

For Emacs, we need to add to our .emacs `(add-to-list 'default-frame-alist '(font . "Meslo LG M DZ for Powerline" ))`, say right after powerline, otherwise we have to set the font every time emacs starts up.

Then, we followed the directions in here
<https://github.com/olivierverdier/zsh-git-prompt>, to clone the repo, get
Haskell, build it, and put a reference to it in our .zshrc file.

And that was that. One seriously pimped-out command line, advertising to all and sundry that here be real programmers, and also actually helping us out quite a bit.