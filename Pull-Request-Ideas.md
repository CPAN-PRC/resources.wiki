Here are some ideas for tackling PR assignments, rehashed from [NEILB][1] and [IRC - thanks to Sawyer X][2]

## Code

1. Fix a bug. Have a look at the distribution's bug list, which you'll find linked off
   the lefthand sidebar in MetaCPAN. Check for bugs in both the github repo's issues list,
   and the distribution's queue in RT. Some dists have bugs in both places.
1. When fixing bugs, ensure that those bugs are actually _not_ fixed on git master. IOW, they may have been fixed on git master but just not published to CPAN.
1. Trawl through the code looking for items marked _TODO_, _FIXME_ or comments in code itself
   talking about some other way to do something. 
1. Use [strict](https://metacpan.org/pod/strict) and [warnings](https://metacpan.org/pod/warnings). You may need `no strict 'refs'` in some cases.
1. If the distribution uses old school OO, maybe switch it to use [Moo](https://metacpan.org/pod/Moo).
   Discuss this with the current maintainer before you start it though,
   as they may not want the additional dependencies.
1. Profile the module using [Devel::NYTProf](https://metacpan.org/pod/Devel::NYTProf) and see if you can address
   any obvious hot-spots.
1. Look at the other modules that your module is using.
   Is there a better module that could be used?
   For example you might replace [File::Slurp](https://metacpan.org/pod/File::Slurp) with the more recent [File::Slurper](https://metacpan.org/pod/File::Slurper).
   What other replacements could we suggest?
1. Are there modules being `use`'d that could be `require`'d only if needed?
1. Re-factor any use of indirect method notation
   (`Foobar->new` rather than `new Foobar`).
1. Should any of the modules used have a minimum version specified against them. Check what functionality
   your assigned dist is using, then look at the Changes file for the relevant modules, to see if there's an
   important fix or feature that's relied on.

## Tests

1. Add a test for a bug. If there are bugs listed which aren't exposed by the existing
   testsuite, then you could add a test for one or more of them.
   Learn about the [TODO block](https://metacpan.org/pod/Test::More#TODO:-BLOCK)
   in [Test::More](https://metacpan.org/pod/Test::More), so that your test won't stop the module installing.
1. [Check the coverage of the testsuite](http://blogs.perl.org/users/neilb/2014/08/check-your-test-coverage-with-develcover.html), using [Devel::Cover](https://metacpan.org/pod/Devel::Cover).
   If it's not 100%, add some tests to improve coverage.
1. If the distribution has any [CPAN Testers failures](http://blogs.perl.org/users/neilb/2014/08/fix-your-cpan-testers-failures.html), you could try and fix them.
   This may only require adding a missing pre-requisite module.
1. Are there regular tests which should be release tests?
   For example, failing pod coverage shouldn't prevent a module from being installed,
   so it should be a release test, not a regular test.
1. Add Travis support to the distribution - [simple introduction](http://blogs.perl.org/users/neilb/2014/08/try-travis-ci-with-your-cpan-distributions.html).
   You should talk to the distribution' maintainer before doing this.

## CPAN Conventions

1. Have a look at the distribution on CPANTS, and address anything identified there.
   ("[get CPANTS clean](http://blogs.perl.org/users/neilb/2014/08/get-cpants-clean-on-cpan-day.html)"). Some of the items covered by CPANTS are listed below.
1. Ensure the [minimum Perl version is specified](http://blogs.perl.org/users/neilb/2014/08/specify-the-min-perl-version-for-your-distribution.html) in the distribution's metadata,
   and in the code.
1. Ensure the distribution has a `Changes` file.
1. Run perlcritic ([Perl::Critic][PC]) and see whether that identifies things you could/should address.
   Everyone has different preferences for perlcritic, so if unsure, check with the maintainer before
   making changes which might be a matter of taste.
1. Older dists often have a testsuite called `test.pl` in the toplevel directory, unlike the modern convention,
   which is a collection of `*.t` files in a `t/` directory. If your dist has a `test.pl`, refactor it.
1. Older dists will sometimes have the modules in the top directory, rather than in `lib/`. Move them down.

## Documentation

1. Ensure the [module has a good abstract](http://blogs.perl.org/users/neilb/2014/07/give-your-modules-a-good-abstract.html).
1. Ensure the [module has a good SYNOPSIS](http://blogs.perl.org/users/neilb/2014/07/give-your-modules-a-good-synopsis.html). The SYNOPSIS doesn't have to illustrate every feature of the module,
   just canonical usage.
1. Ensure the [module has a good SEE ALSO section](http://blogs.perl.org/users/neilb/2014/07/give-your-module-a-good-see-also-section.html) in the doc.
   This can take time, as you'll need to search for similar modules.
   If some of these other modules are more appropriate to use in some situations,
   you could update the documentation to reflect that too.
1. The first paragraph of [the DESCRIPTION section](http://blogs.perl.org/users/neilb/2014/08/craft-the-first-paragraph-of-your-description.html) should be a concise description of what the module
   provides / is for.
1. Fix typos in the documentation.

## More thoughts

1. If you're still hungry for more, search for questions asked on sites like StackOverflow, Perlmonks etc. related to your assigned module. Chances are, if those questions reveal some misunderstanding, that's a documentation or code bug that's *yet* to be fixed.
1. See if there's a dedicated IRC channel for the distribution. If so, ask for suggestions in there.


See also: [PR Etiquette][3] and [Pull Request Ideas (from neilb's blog)][4]

[1]: http://neilb.org/2014/12/31/pr-ideas.html
[2]: http://irclog.perlgeek.de/pr-challenge/2015-01-02#i_9878435
[3]: http://neilb.org/2014/12/31/pr-etiquette.html
[4]: http://neilb.org/2014/12/31/pr-ideas.html
[DC]: https://metacpan.org/pod/Devel::Cover
[PC]: https://metacpan.org/pod/Perl::Critic