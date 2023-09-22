Hello, and welcome to [ASWF Dev
Days 2023](https://sites.google.com/view/aswfdevdays/home)!

## What is Dev Days?

The [Academy Software Foundation](https://www.aswf.io) is sponsoring a
[Dev Days](https://sites.google.com/view/aswfdevdays/home) event
October 12-13 to promote interest in contributing to open source
software projects. This event encourages new developers by stepping
you through making a simple contribution to one of the [ASWF
projects](https://www.aswf.io/projects) - OpenEXR, MaterialX,
OpenColorIO, OpenImageIO to name a few. The OpenEXR project also
maintains [Imath](https://github.com/AcademySoftwareFoundation/imath),
the C++ and python library of 2D and 3D vector, matrix, and math
operations, and we welcome contributions there as well.

To participate, any contribution qualifies, but consider choosing a
task marked "good first issue" on one of the ASWF project GitHub
repos. These issue are simple changes that require minimal expertise
in the project codebase, some as simple as formatting fixes to the
project documentation. Project maintainers will be on hand to shepherd
you through getting the contributor license agreement approved,
forking and cloning the GitHub repo, making and testing the change,
and submitting a pull request. When you’re done, you’ll understand the
process and have first-hand experience with contributing to an open
source software project, and you may have made some new connections
with developers across the industry.

Check out the [ASWF Dev Days
site](https://sites.google.com/view/aswfdevdays/home) and the
participating projects, and if you are interested in participating,
please register
[here](https://docs.google.com/forms/d/e/1FAIpQLSf3IWoxfQSUfEvsLDVL0uvn1tnER-kSctR3WVrNeW_nAIJpJw/viewform)!
If you have questions, please reach out, or join the #devdays slack
channel on the [ASWF Slack](http://slack.aswf.io/) instance.

If you are interested specifically in OpenEXR or Imath, say hi on our
Slack or mail list:
[academysoftwarefdn#openexr](https://academysoftwarefdn.slack.com/archives/CMLRW4N73)
or openexr-dev@lists.aswf.io.  Introduce yourself, and let us know
what you'd like to work on (or ask for advice on what to work on).

## Why Is This Helpful to You and Your Company?

Participation in open source projects can be an enriching professional
experience: becoming more knowledgeable about, contributing to, and
steering technologies that are critical to us and the industry as a
whole, while collaborating with, learning from, and having your work
seen and acknowledged by your peers at other studios. This event is a
low-stakes way to dip your toes into any of these projects for a day.

This is for you to get something out of, but it's also of benefit to
our companies. These projects are not just fun, do-gooder tasks. Every
one of the ASWF projects is a critical technology underlying our tools
and productions. Sometimes, though, we may have only one person who is
knowledgeable about the internals and feels comfortable fixing or
enhancing these projects, and that's a risk given how important they
are. And properly maintaining an industry-critical software tool is a
lot of work! So it's helpful for us to have multiple people who feel
like they can jump in and make changes needed.

## Tools You'll Need

Making a contribution involves several tools and technologies,
although the project community can help you through the process if you
have never used them.

Don't be scared away if you haven't used these tools! The basics are
easy to learn.

The basics include:

* **GitHub** - OpenEXR and Imath are hosted on GitHub, so
  contributions use the GitHub interface. You'll need a GitHub account
  in order to contribute. You'll fork and clone the OpenEXR/Imath repo
  for your contribution.

* **git** - Git is the version control system though which you make
  contributions to the project. You'll create a branch and a commit
  (and don't forget to
  [sign](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)
  it!).

* **CMake** - building OpenEXR and Imath requires CMake, although the
  installation documentation should step you through the process
  without any deep knowledge.

* For changes to the website, or the example source code in the
  technical documetation, you'll need to use
  [sphinx](https://www.sphinx-doc.org) and
  [reStructuredText](https://docutils.sourceforge.io/rst.html).

* **C++** - many of the project ideas for OpenEXR/Imath require using
  C++, although a basic introduction should be sufficient.

Hopefully, the documentation on https://openexr.com and
https://imath.readthedocs.io should be sufficient to explain the
process. If you find it confusing, consider submitting an edit to make
it easier for newcomers!

## Preparation

Check out https://sites.google.com/view/aswfdevdays/home, and register
through the [online
form](https://docs.google.com/forms/d/e/1FAIpQLSf3IWoxfQSUfEvsLDVL0uvn1tnER-kSctR3WVrNeW_nAIJpJw/viewform).

Before October 12:

- If you're doing this at work, arrange with your supervisor to get
  the time on those days to work on it.

- Also, speak to your manager about signing the Contributor License
  Agreement. The information that your legal department will likely
  need is
  [here](https://contributor.easycla.lfx.linuxfoundation.org/#/cla/project/2e8710cb-e379-4116-a9ba-964f83618cc5/user/564e571e-12d7-4857-abd4-898939accdd7).
  This declares that you have the rights to the code you are
  contributing, and it's required even for small changes.

- If you are a student or not currently employed, you can sign the CLA
  as an individual. 

- Create a GitHub account if you don't already have one. Check with
  your supervisor to be sure, but most open source developers use
  their personal emails for their GitHub accounts, so that their
  GitHub profile and contribution history follows them from company to
  company.

- Read the OpenEXR [contribution
  guidelines](https://github.com/AcademySoftwareFoundation/openexr/blob/main/CONTRIBUTING.md),
  which explains the expected workflow and policy around pull
  requests, and the coding guidelines. Also read the project [Code of
  Conduct](https://github.com/AcademySoftwareFoundation/openexr/blob/main/CODE_OF_CONDUCT.md).

- Fork the OpenEXR and/or Imath GitHub repo, clone it locally, and
  follow the [install
  instructions](https://openexr.com/en/latest/install.html#install) to
  build it from source.

## Choosing a Task

The hardest part is settling on something to do! But don't overthink
it.

Ideally, choose a task that's big enough that you'll learn something
and that will be helpful to the project, but small enough that you can
probably complete it with one day's effort. Hard enough to stretch
you, easy enough to leave you excited and wanting more.

For ideas, consider the "good first issues" on either the [OpenEXR
Issues](https://github.com/AcademySoftwareFoundation/openexr/issues)
page or the [Imath
Issues](https://github.com/AcademySoftwareFoundation/Imath/issues)
page.  Feel free to choose any other issue as well, or any other
contribution that you find appealing.

Generally speaking, several areas are good for a first contribution:

* Fix the documentation. There are numerous formatting glitches that
  need to be fixed, which is a good introduction to reStructuredText.
  Also, there are some glitches with the example source code on the
  website, a gentle introduction to the API. And of course, if any of
  the explanations on the website aren't clear to beginners, we
  welcome suggestions to improve the industructions.

* Add a test. OpenEXR and Imath use SonarCloud to report code coverage
  on the test suite, and the online report to see lines of code that
  are never executed. Extend the code to reach these lines and
  validate the benahvior, which in some cases is quite simple. OpenEXR
  is
  [here](https://sonarcloud.io/component_measures?metric=coverage&view=list&id=AcademySoftwareFoundation_openexr)
  and Imath is
  [here](https://sonarcloud.io/component_measures?metric=coverage&view=list&id=AcademySoftwareFoundation_Imath).

* Add an example image to the [image
  repo](https://github.com/AcademySoftwareFoundation/openexr-images)
  and [online
  gallery](https://openexr.com/en/latest/_test_images/index.html#test-images). These
  simple files are meant to illustrate the behavior of the file
  format, but many features are missing from the suite.

  




