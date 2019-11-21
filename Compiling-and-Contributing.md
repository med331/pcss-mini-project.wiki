Following the ever enticing Open Source spirit, this project does of course accept contributions from members of the public. I'm sure that sentence got you very exited, however, in order to contribute meaningfully to our amazing codebase, you must first know how to compile and run the code. For this, you only really need two things:
1. The [CodeBlocks IDE](http://www.codeblocks.org/).
2. Some kind of C++ compiler (this might ship with CodeBlocks, idk).

Note that, unless you're using an insanely old mac operating system (we're talking pre 2013 here), the CodeBlocks IDE is only available for Windows (and maybe Linux, haven't tried).

Have you installed CodeBlocks? Good. Remember how I told you you'd only really need two things to get started? I lied. You actually need three, because you also need [Git](https://git-scm.com/). To be fair, you can also just download the code from the big green button on the [repo page](https://github.com/med331/pcss-mini-project), but where's the fun in that.

With **everything** installed, start by navigating to a suitible location in your file system and do `git clone https://github.com/med331/pcss-mini-project` followed by a swift `cd pcss-mini-project`. Now dive into the source files, starting with the `src` folder and then either the Client or Server codebase folders. Then open the `.cbp` file in CodeBlocks (For example, in the Client codebase, the appropriate `.cbp` file is `Client.cbp`)

Now you should be greeted with a nice big bright white screen with lots of colored lines, but before you magic fingers can race across the keyboard, creating the next blackjack smash hit, you must first insure you have the correct compiler configurations. To do this, go to _settings_ in the top bar, followed by _compiler..._. In the pop-up window, under _general_, select the option _"Have g++ follow the c++14 ISO c++ language standard [-std=c++14]"_.

Now, the code should be able to compile. If that is not the case, I'm sorry, but I guess you're just not the chosen one. If by any chance the code actually compiles, remember, if you decide to sell your new master piece of a game, you owe me 20%. I will find you.