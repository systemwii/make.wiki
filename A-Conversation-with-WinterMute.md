DevkitPPC's maintainer WinterMute asked [in his blog post](https://davejmurphy.com/the-confusion-of-cats/) for users to approach him about projects that will impact the GC/Wii homebrew ecosystem, so I heeded his request and posted an [issue](https://github.com/devkitPro/devkitppc-rules/issues/9) about this Makefile setup.

I spotted him removing the link to this repository from the OP... 

<img width="239" alt="image" src="https://github.com/user-attachments/assets/67e586b7-3fae-41f5-9b56-f891381ded30" />

This is disgusting ngl. That's crazy that people can put words in each other's mouth and delete the evidence like that. Very bad for those of us with gaslighting traumas. Well, I suppose I must rescue my writing from his control. This is a copy of the discussion between him and me (I tried to recover my original words from memory...), showing his interesting attitude towards the Makefiles, towards his own work and my reinvention of it.

## Transcript

In response to “The confusion of cats.”, I want to show you the [Make setup](https://github.com/systemwii/make/) I made to replace this one, for your consideration.

I lost a few days trying to get this repo’s Make setup to do what I needed it to do, and was unaware of the prospect of using a better tool than Make. It is what it is, and this Make setup is the result.

### Feature Request

#### What feature are you suggesting?
##### Overview:
A set of Make rules that can be installed side-by-side with the ones in this repo, and whose usage is also currently supported via including them as git submodules.

##### Nature of Request:  
[ Remove all that do not apply to your request. ]
- Addition
- Change
- Removal
  - [Ex: Removal of certain features or implementation due to a specific issue/bug or because of low quality code, etc.]
 
Would be up to you how to use these. If you do decide to bundle them with DevkitPPC then I would be happy being able to remove a ton of git submodules in my projects. The setup is still new and bugfixes coming so I would wait a month for no new commits before including. If I find any problems then I will fix them, document them in the readme or open issues on that repo. 

#### Why would this feature be useful?
The Make setup in this repo is universally used in projects, and most users seem to struggle to get them to work properly, with the modifications they make to the makefiles being hard to spot and maintain. I’ll give a rundown of the problems my setup resolves:

- out-of-tree builds: users can specify a folder for build output
- elimination of “[advanced vpath method](https://make.mad-scientist.net/papers/multi-architecture-builds/#advanced)”: this method causes a huge increase in cognitive load deciphering makefiles and relative paths to get them working, and makes everything fragile with for example it being impossible to specify a build cache folder 2-levels deep. also improves performance by cutting down on recursive make calls
- recursion: builds recursively by default and has a non-recursive option (specify E=1)
- better dependency tracking: non-reliance on $^ means every dependency can be encoded as a rule, fixing things like library dependencies, binary objects on source objects, etc.
- incremental linking + symbol hiding: allows libraries to be linked in sublibraries (so top-level needn’t be aware of subsublibraries) and symbol names to be reused anywhere without triggering multiple definition errors; this is meant to be proper module behaviour. note that installed libraries can still be linked at top-level only
- multiple source folders: supported without requiring path gymnastics in include directives
- injected binary files: no longer have to add rules for every extension
- documentation

---

Most users get along just fine with the Makefile system we have, don't be misled by a vocal minority who, for the most part, don't really understand what it was we set out to solve by building the system. There are some issues of course and, with the benefit of hindsight, I would perhaps have gone for a slightly different approach. We have looked at ways to try and improve things many times over the years but they all ultimately seem to add complexity for no particularly good reason, as yours does.
 
The salient paragraph of ["The confusion of cats"](https://davejmurphy.com/the-confusion-of-cats/) is this one.
 
> We do need help with many things and it would be good if people approached us before embarking on huge projects that will impact on all the toolchain users. Ideally we’d like to see more collaboration towards making things better for everyone and we have very strong opinions on how that can work best but we need more people who understand the vision. We need more people who don’t buy into the diversity and competition myth, who understand the paradox of choice and who are willing to contribute for the greater good.
 
I hate rejecting efforts like this, you've obviously put in a lot of work but unfortunately it seems to me that the purpose of the build system in the first place has been misunderstood and, if I'm honest, the points you make seem kind of wrong headed in the first place. Used properly the Makefiles we provide recurse once so any performance enhancement from not recursing is really quite minimal. There are also aspects of the work you've done that really belong in libogc where they can be used by everyone and not just the homebrewers who copy what you've done into their own projects where will become fragmented and messed around with to the point that ultimately something we do in devkitPro tooling will break it and users are being advised to vandalise the infrastructure we created to support many projects for the sake of a single project for a single platform.
 
Currently we're looking at using cmake instead while preserving the Makefile based system we built over many years for the sake of older homebrew projects. Adding a third buildsystem makes no sense and simply adds to an already heavy maintenance burden. It would have been better to ask us about the problems you had with the existing system first rather than reinventing it then coming to ask.

---

**WinterMute** closed this as completed

---

thanks for the prompt response :)

don't worry about me reinventing and then asking; i mentioned your essay because i hadn't intended to ask, but reading it convinced me you'd like to know about projects that have some will to give back and work towards the common good. at the very least, despite the excessive time it took, i am very happy with my setup for my own projects

as for whether i should've done the reinvention off my own hand, it's done now, but worth a post-mortem. i did feel a bit uneasy about using Make, which i had a baaad feeling about, but was wary of messing with a specialised embedded toolchain i knew little about, since i haven't done that much c/c++ in my life, and tbh i wasn't super happy with CMake in my old job either. i was neither aware that CMake was an option on DevkitPPC, nor am i entirely certain whether it's ready for use from what you're saying (if not then we have to consider that it's been 10 years since the heyday of Wii homebrew and there's no CMake setup, so it's good to have short-term solutions). i read the Makefile tutorial online and a reinvention seemed approachable. of course, many people like to quietly sort their own problems out before asking for help, and i tried but ran into irrecoverable dead ends twice trying to get the existing Makefile setup to work the way i wanted it to. in my judgement, this was primarily caused by the setup being fragile, with particular reference to the "advanced vpath method" i mentioned. you're right that the extra recursive call's performance impact is w/e, but the impact on relative paths was anything but for me. as a result, i decided to redo it rather than trying to ask for help

i think you point about the paradox of choice is important, but the truth is somewhere in between. i was very careful to take my projects in a direction i considered good for the ecosystem, hence the fairly extensive use of submodules and abstracting out libraries. discussions with DacoTaco have led to, for example, being able to remove some dependencies and proliferation thanks to the inclusion of a new SHA1 API in libogc. the parallel Make setup goes against this push towards simplification, which is to say i considered it absolutely necessary. and even then, i made it a submodule by default, with an option to install in a non-destructive way

whether i'm right on the cost-benefit is ofc a matter of discussion :P from my PoV, the complexity introduced by incremental linking, symbol hiding and automatic recursion is of debatable merit; these were decisions taken to get it to work the way i morally felt it should, more like my preferred languages like Go (e.g. the global symbol pollution from libraries thing cringes me out and i just had an instinct it needed fixing). imo, removing these things would leave my setup as a universal improvement on the existing one, in terms of simplicity, robustness and ease-of-use

i don't respect vocal minorities but also dislike the argument that nobody is complaining so it must be fine... my analysis comes mostly from observing the struggles of devs on the ground, often long gone but whose work i'm continuing, and the state of the Makefiles (and added batch files...), as well as my own demands from the system and the changes made by competent devs from projects i respect. i think it's also important for the greater good we work towards to take into account best practices from beyond homebrew development, and to be flexible to meet people where they are, to an extent, cos our visions are often too personal and over-fitted to our way of thinking

anyway yeah i'd be glad for any of my ideas to be used in the Makefiles or libogc or wherever appropriate 👍

---

> an into irrecoverable dead ends twice trying to get the existing Makefile setup to work the way i wanted it to

This, most often, is simply trying to use the build system in a way it was never intended to be used and not understanding what it was designed for in the first place. I understand you're protective of all the time and effort you put into this but, from our perspective, you took several wrong turns which make it impossible for us to make use of or recommend the approach you've taken. C and C++ aren't Go and language paradigms often don't translate well. Libraries should, for the most part be provided externally, not just chucked in a source tree. We were also endlessly attempting to get people to use the build system provided by projects they were trying to port & not just slapping a Makefile in place of autotools, cmake or meson. Unfortunately many people refused to listen because it was "too hard" despite our best efforts to smooth the way.

The simple explanation is that it was intended to promote the use of Makefiles and dependency tracking in a world where people were trying to build whole projects by putting the whole command line in a batch file.

This is an issue tracker though, it isn't a discussion board.

---

**WinterMute** closed this as not planned

## Commentary

The graveyard of other issues on that repository is also worth a read. If you try to exert control to the extent of putting words in people's mouths then your dream of being dictator of your own ecosystem will be stymied by this kind of thing – a permanent warning to others to not answer your request for collaboration in the future.

– pyorot