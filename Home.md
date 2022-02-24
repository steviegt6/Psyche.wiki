Welcome to the Psyche wiki/documentation landing page. Here, you can find various links to other useful articles.

# Psyche
_Psyche_ is a fork of Shadow Mario's _Psych Engine_. View the README in the root directory of this repository (on the `devel` branch, which is the default) for more information.

## Modding
_Psyche_ is planned to interface with an extensive modding system powered by either `hscript` or `interpret` (TBD). Read more about modding plans [here](modding).

# Object-Oriented Programming and You
Psyche has the express goal of enforcing good, healthy, and useful OOP practices to facilitate easy and powerful modding support. The end goal is to remove the need to perform external modifications to the source code, sort of like [MinecraftForge](https://github.com/MinecraftForge/MinecraftForge). Psyche is a high-level modding API and (soon to be) nearly full rewrite of the _Friday Night Funkin'_ game with features carried over from _Psych Engine_.

## EventBus
* *Main article: [EventBus System](eventbus-system).*
----
The EventBus model produces a way for objects (components) to communicate with one another in easy, manageable ways.

## Dependency Injection
* *Main article: [Dependency Injection](dependency-injection).*
----
Dependency injection is a core OOP concept that dictates that logic should be written into "dependencies". In other words, it means that when you have a complex structure such as a large class, the logic in that class should be offloaded to individual objects that you can implement yourself.