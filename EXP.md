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


* Code quality is of utmost important at checkstyle and several checks are run on a PR before it could be merged which also helps improve the developer's skill
* Divide and Conquer. During the initial phases it so used to happen that the produced work resulted in a lot of diff counts during regression testing making the corresponding diff reports huge and making it easy to miss something here or there. Later on, as I learnt splitting work into easily achievable tasks it became evident that having several small tasks speeds up the developement much more than working in bigger chunks. This also eases things for the reviewers resulting in quicker acceptance of code.
* Several objectives had to be achieved in the short span of the project period. Chasing deadlines imposed a greated need for parallelism in work.
* Insight into parsing theory and working with ANTLR.
* Walking through specifications. The work mainly related to javadoc parsing in checkstyle. Grammar , that's used for parsing design is to be based on corresponding specifications. The grammar mainly appeals to the HTML specification and the oracle documentation guidelines. Discussions for designing anything tend to take a lot of time which sort of demands one's efficient at quickly extracting the details from specifications and presenting the alternative designs that can be concluded.