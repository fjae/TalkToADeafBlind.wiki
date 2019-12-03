Welcome to the TalkToADeafBlind wiki!

The idea of this project is to develop a multilayer app making anybody able to talk to a deafblind person.

Main idea is to tech to develop it. The architecture is simple:
- Google Material as UI(Angular Material is more extended)
- UI will interact with the mobile phone vibrator translating from your language to morse vibrations.
- To do that, that UI will interact using REST API with the back end where every letter will be translated to its morse value.
- We will start in English, but the architecture will be ready to give support to any of the non-latin extensions and unusual-variants gathered on: https://en.wikipedia.org/wiki/Morse_code

Development notes:
- We are going to use Archimate as Architecture modeling tool and requirements management tool.
- Google/Angular Material as front-end layer
- Java for RESTFul API and back-end business logic
- MyBatis as persistence layer
- MySQL as Database

We will try to do it "Any Cloud Provider Friendly" (Azure, AWS, Oracle Cloud, Google Cloud, etc...).

Any collaboration/donation is always welcome, just get in touch and we will discuss further details. Drop an email to:
franciscojose.alcazarescuder@gmail.com

PLAN AND EXECUTION:
- 20191209 - Start requirements gathering contacting ASOCIDE and ONCE to also find any other international entity out.

PENDING/TECH TESTS AND SO (ANY HELP IS WELCOME)
- Check if Google/Angular Material HAPTICS API is covering requirements for Android and iOS.