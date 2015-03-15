# Introduction

Souliss is an open-source project based on contribution from people that has interest in the smarthome and networked devices. There are several ways to contribute in the project, some are listed below:

  * Use Souliss in your home or in your product and provide feedback
  * Report issue and bugs while using Souliss
  * Community support, helping people at their first try
  * Contribute in the Wiki
  * Write code and support with bugfixes

You can share your feedback using the [Community mailing lists](Community) or report issues directly [Issues](Issues).

To contribute you should be a known member of the [Community](Community), open a topic and discuss your proposal to gain edit access to the wiki.

If you want to contribute to Souliss writing code, you should use the below procedure. Is always suggested to join the [Community mailing list](Community) and introduce your self and your ideas.

## Contribute with your code or share your bugfix

Souliss use [Git](http://en.wikipedia.org/wiki/Git_%28software%29) a distributed version control system. What this means is that, even though this page hosts a central repository, there can be many clone repositories with changes of their own, and then some of those can be merged back into the main repository. 

Git as distributed VCS allows multiple people working at same time, without have to sync continuously their work, but just doing it once at end of their activity. *Every one can clone the code and start its own repository, that later will be merged in the upstream code.*

If you haven't used Git before, the best is have a read through the web to understand how it works, the basic workflow is in three steps:
* Clone the code from the main repository
* Apply and commit your changes
* Request your code to be merged back into the main repository

### Install Git

You can install Git from their official website, consider that it has a command line interface and you need to install separately a GUI, TortoiseGit is the one used in Souliss but you can use any other at your option.

### Create your fork

Now that you have Git installed, you can create your clone from the [https://code.google.com/p/souliss/source/checkout checkout] page using the [https://code.google.com/p/souliss/source/createClone Create a clone] button.

It asks few information to fill in and you will get your online repository, move to Source and then Checkout. 

```C
https://code.google.com/r/yourname-yourclonename/source/checkout
```

You can now create your local clone using the _Git Clone_ function from TortoiseGit and passing it the url of your repository, 

```C
https://code.google.com/r/yourname-yourclonename/
```

### Create your own Branch

To maintain several working activities in parallel _Branch_ are used, every people can one one or more branch based on their activity.

Using TortoiseGit you have the _Create Branch_ option, give a name and select from where you would like to start from, Souliss may contain more than one branch. Is *important to Switch/Checkout* in your branch before starting to create or modify code.

If you are there, right-click on any file or folder and in the Git menu you will found the name of your own branch.

### Ready to code

At this point you are free to create and modify your code, test it and ask people in the [Community] to have a try and give feedbacks. Once you are ready, you can ask to merge your code back in the main repository.

### Get your code merged

At this stage, open a [https://code.google.com/p/souliss/issues/entry?template#Review%20request review request] to get your code merged in, specify the url of your clone and specify the owner of the merge.
You should _Pull_ the latest changes from the main repository, the magic of Git is that in most of the cases the merge require no manual action.

At this time you can be asked for minor modification before your code get included in the main repository.