## Open Source Development

I have always liked to code and open source development gives one a purpose to code, an objective to accomplish, collaborators to colloborate with and introduces the much needed formalism to ones work. Before [GSoC](https://summerofcode.withgoogle.com/), I previously had some experience of working with open source softwares. My first detailed exposure was to [Apache POI](https://poi.apache.org/) when I worked with it to develop backend for a mobile app at my internship at [Larsen & Toubro Infotech](https://www.lntinfotech.com/). The attraction to open source was quite natural and my first ever issue fix was for [Apache DataFu](https://datafu.incubator.apache.

Enough context now lets fast-forward to GSoC, which exultingly was well with in a year since my official encounter with open source. I wanted to get into GSoC so much, because as I said I like to code, that I exhausted all 5 project proposal slots. All my project proposals were for checkstyle. 5 May 2017, that's when I was intimated by GSoC folks that my proposal for [Coverage of Documentation Comments Style Guide and performance optimization of Javadoc parser](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2017-Project-Ideas#project-name-coverage-of-documentation-comments-style-guide-and-performance-optimization-of-javadoc-parser) was selected and I was thrilled beyond any words can describe. Approximately the next 3 months, were deemed to be the GSoC official coding period and my project was particularly a big one and one requiring lots of discussions for the colloborators to reach a common conclusion.

Participating into GSoC helped me get credible open source experience at an incredible rate. GSoC adds severe value to open source development by primarily two componentes, one being deadlines and another, an official mentor. About deadlines, as I already mentioned my project was particularly a big one, I spent a good amount of time chasing deadlines. You can't get to understand real work flow, real compromises in code that you have to make, real efficieny and smart work until you are put on a clock. About mentor, well, working with mentor helps you speed up work and one can directly gain from the mentor's official experience which is pretty great considering that mentors generally tend to people who are very well toned in software development.

Overall, participating into GSoC was a pretty delectable experience for the code monster within me. I got to know several work flow patterns and bottomline being I got to know how to get the work done. To summarize, my GSoC was full of discussions, speculations, skimming through specfications, bug-fixing, desgining a grammar for javadoc, chasing deadlines, and meeting objectives. 

***
##  Coding Standards

One of the great things about working with checkstyle is that you get to practise what you preach. What I mean to say is, since checkstyle uses itself to validate its own source and asserts the coding conventions and style quite thoroughly throughtout the code you get to know more and more of the industry wide coding standards as you work on checkstyle. In fact one of the objectives of my project was to come up with coverage of javadoc [styling guidelines from oracle](http://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html). It was designed to be the second part of the project but wasn't actually pursed in the project since the javadoc parser happens to need further optimzation before that. The coding conventions upheld by checkstyle are reflected by the following checkstyle configuration xml file specifying the checks used by checkstyle before accepting any new code

[checkstyle_checks.xml](https://github.com/checkstyle/checkstyle/blob/master/config/checkstyle_checks.xml)

Checkstyle is used to by several other repositories one of them being [Google Gauva](https://github.com/google/guava). The coverage of the coding style enforced by checkstyle for the guava library can be seen [here](http://checkstyle.sourceforge.net/google_style.html)

**See Also**: [Oracle code conventions](http://www.oracle.com/technetwork/articles/javase/codeconvtoc-136057.html), [Oracle javadoc syntax](http://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html) (_as recognized by its javadoc tool_)


***

## Software Testing

Code quality is of utmost important at checkstyle. A legion of checks validate the code before it can be added to checkstyle. Just a rough overview of an `mvn verify` for checkstyle would let you know what I am talking about. There are more than 2300 tests in UTs for checkstyle right now and the number is for sure not to decrease. If I remember correctly. there were not more than 1800 or 1900 checks when I first started with checkstyle, a few months before GSoC that is. So yeah, I was talking about the verify lifecycle phase of maven for checkstyle. First all these tests get deployed. After that checkstyle uses itself to validate its source code. After checkstyle, [sevntu-checkstyle](https://github.com/sevntu-checkstyle/sevntu.checkstyle) validates the source code. After that [pmd](https://pmd.github.io/), [finbugs](http://findbugs.sourceforge.net/), [spotbugs](https://spotbugs.github.io/) try to cover all the potential bugs in the code. Finally, all the new code added should be covered and that is asserted by [cobertura](http://cobertura.github.io/cobertura/) which apparently instruments the code and hearing about code instrumentation always makes me go "woah !". One more thing, coverage shouldn't be considered sufficent to gauge the quality of the test code which I have personally experienced in my work and for the same reason folks at checkstyle brought [PIT mutation testing](http://pitest.org/) into the picture which also happens to be my favourite test-suite in checkstyle, just a side note. PIT tests basically introudce mutations into the code, modify/remove source lines of code unpredicatbly, and if at least one UT fails for a mutation then that mutation is considered to be covered or killed. Repositories can set whatever mutation coverage is desirable to them for each module and for the whole code. One more thing, pit tests aren't executed during the verify phase but are executed on CI servers, but can be executed manually with the testing profiles using commands like `mvn $PROFILE clean verify org.pitest:pitest-maven:mutationCoverage;`. So yeah, I haven't worked with enough repositories to say that checkstyle is at the postive extremum of testing in the open source spectrum but I would say that anyway, cheeky me. So yeah, that is just the testing done on the local, after you create a PR, which is the only way checkstyle accepts code from general public, several more checks run on the updated code from about 10 different CI severs which I shall be covering in the section that follow. And if all this was not good enough, a separate regression testing tool is hosted at [checkstyle/contribution](https://github.com/checkstyle/contribution/). This regression testing tool actually was quite vital for my project and was further developed in it. Basically we needed to make sure that changing ANTLR grammar for javadoc didn't result in unexpected parse trees or break anything else. More on it below.

**Random Links**

[Regression Testing tool](https://github.com/checkstyle/contribution/tree/master/checkstyle-tester)

[Sample cobertura report]()

[Sample PIT report]()

***

## CI

To _precisely_ define and differentiate and understand continuous integeration, continuous deployment and continuous delivery has been some task for me. I feel much comfortable at just intuitively grabbing the concept from whatever the name directs at. Anyway, theoritical disucssions about these concepts is for some other day and we can just dive into the CI servers at checkstyle. Checkstyle uses more than 10 CI servers as of Aug, 2017 and there statuses for the main repository can be looked at below:




* Divide and Conquer. During the initial phases it so used to happen that the produced work resulted in a lot of diff counts during regression testing making the corresponding diff reports huge and making it easy to miss something here or there. Later on, as I learnt splitting work into easily achievable tasks it became evident that having several small tasks speeds up the developement much more than working in bigger chunks. This also eases things for the reviewers resulting in quicker acceptance of code.
* Several objectives had to be achieved in the short span of the project period. Chasing deadlines imposed a greated need for parallelism in work.
* Insight into parsing theory and working with ANTLR.
* Walking through specifications. The work mainly related to javadoc parsing in checkstyle. Grammar , that's used for parsing design is to be based on corresponding specifications. The grammar mainly appeals to the HTML specification and the oracle documentation guidelines. Discussions for designing anything tend to take a lot of time which sort of demands one's efficient at quickly extracting the details from specifications and presenting the alternative designs that can be concluded.