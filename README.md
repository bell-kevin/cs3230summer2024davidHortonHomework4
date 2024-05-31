<a name="readme-top"></a>

# CS 3230 Assignment #4

https://cs3230-student-4-5c0302076aeb.herokuapp.com/answer/CanYouEat

Goal: use abstract classes to clean up your REST API and get it up in the cloud.

Instructions:

● Do “git checkout -b assignment4” from the branch that has your work for assignment #3.

● Write some code:

  ○ Building off of last week, we’re gonna make your RESTful API use more code-reuse and
    have it up and running in the cloud.

  ○ Convert your answer generation interface from last week into an abstract class

    ■ It should have an abstract method for getting a list of answer Strings

    ■ It should have non-abstract method(s) for calculating the answer

    ■ Each implementation of the old interface (i.e. each question specific answer
      generator) needs to be updated to extend the new abstract parent class.

  ○ Create another abstract class that extends the first one

    ■ Call it something like AngryAnswerGenerator

    ■ Override the non-abstract method for getting the answer in the parent and...

      ● Call “super” first thing to get what the normal answer would be

      ● Make it all caps

      ● Add some exclamation marks to the end

      ● Return that now much angrier looking text instead of the normal text

    ■ Choose at least two of your answer generators to override this new second
      abstract class

● Deploy your service to Heroku to get it up into the cloud:

  ○ Do “git checkout main” and “git pull” to get on the on the latest of your main branch

    ■ If you have uncommitted changes in your assignment4 branch you can either
      commit them or stash them (by doing “git stash”)

  ○ You should have received an invite to collaborate on a Heroku project which I created for
    you (in my account which I am paying for). Click the “Accept Invitation” link and create an
    account with Heroku.

![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/invite.PNG)

![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/heroku.PNG)

  ○ Login to Heroku and go to https://dashboard.heroku.com/apps and make sure you see
  an app there. Take note of the app name, click into it, and click on the Deploy tab.

![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/Screenshot%20from%202024-05-30%2021-27-48.png)

  ○ Follow the instructions on the screen to “Deploy using Heroku Git” (easiest in my
  opinion). Install the Heroku CLI, run “heroku login”, do “heroku git:remote -a
  nameofyourapp” in the root of the project, and then run “git push heroku main”.

  ![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/Screenshot%20from%202024-05-30%2021-09-50.png)

  ![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/Screenshot%20from%202024-05-30%2021-13-25.png)

  ○ It’ll spit out a bunch of logs. When you see “https://thenameofyourapp.herokuapp.com/
  deployed to Heroku” then that means it completed successfully.

  https://cs3230-student-4-5c0302076aeb.herokuapp.com/answer/CanYouEat

  ○ Test it by putting this URL in your browser:

    https://thenameofyourapp.herokuapp.com/answer/oneOfYourIntentNames

![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/Screenshot%20from%202024-05-30%2021-22-41.png)

![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/fact.PNG)

  ○ Get back onto your assignment4 branch

  ○ Going forward, in order to push changes to heroku from your assignment branches
    commit your changes and do: “git push heroku assignmentbranch:main”. You can run
    this command whenever you want.

  ○ You still need to run “git push” like normal to push to GitHub.

  ○ Here are some helpful Heroku CLI commands to run in the root of your project:

    ■ see the logs of your app: “heroku logs --tail”

![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/Screenshot%20from%202024-05-30%2021-17-24.png)

![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/Screenshot%20from%202024-05-30%2021-17-36.png)

    ■ to restart it: “heroku restart”

● Double check that the project compiles and everything works

● Stage your changes: git add .

● Commit your changes: git commit -m “write a good commit message here”

● Push your commit: git push -u origin assignment4

● Run the generateAssignmentFile gradle task

![p](https://github.com/bell-kevin/cs3230summer2024davidHortonHomework4/blob/main/Screenshot%20from%202024-05-30%2020-59-34.png)

● Upload the submitToCanvas.asn file to Canvas

Here’s the rubric for how the 30 total points are divvied up:

Points Item

10 The project compiles

5 There’s an abstract class that handles the logic for generating answers,
including randomization.

5 Each of your answer generators extend the new abstract class and override
the abstract method to provide possible answers.

5 There’s another abstract class that extends the first and has an overriding
method for making text angry (using super). It is implemented by at least two
of your answer generator sub-classes.

5 The cloud endpoint works as expected when I call
/answer/{theNameOfOneOfYourIntents} against your app URL.

--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
