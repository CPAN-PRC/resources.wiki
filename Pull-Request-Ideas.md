Here are some ideas for tackling PR assignments, rehashed from [NEILB][1] and [IRC - thanks to Sawyer X][2]

* Start by looking at issues on Github. If issues look ancient or not touched at all, it might be a good idea to buzz module owners about it. They may just have fixed it and not changed issues' status. 
* Next, go over RT tickets. RT is where modules have their issues filed. This is mostly from cpantesters, although bugs are also filed on Github where possible.
* Trawl through the code looking for items marked _TODO_, _FIXME_ or comments in code itself talking about some other way to do something. 
* Look for code coverage ([Devel::Cover][DC]), documentation issues or any code issues highlighted from perlcritic ([Perl::Critic][PC]).
* If you're still hungry for more, search for questions asked on sites like StackOverflow, Perlmonks etc. related to your assigned module. Chances are, if those questions reveal some misunderstanding, that's a documentation or code bug that's *yet* to be fixed. 

See also: [PR Etiquette][3] and [Pull Request Ideas (from neilb's blog)][4]
[1]: http://neilb.org/2014/12/31/pr-ideas.html
[2]: http://irclog.perlgeek.de/pr-challenge/2015-01-02#i_9878435
[3]: http://neilb.org/2014/12/31/pr-etiquette.html
[4]: http://neilb.org/2014/12/31/pr-ideas.html
[DC]: https://metacpan.org/pod/Devel::Cover
[PC]: https://metacpan.org/pod/Perl::Critic