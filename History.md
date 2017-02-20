This is the full history of the OPWS project, as of February 4 2017, in terms of what happened when: slightly higher-level than just the raw Git commits ("some profiles were added, changed, or removed" is an implicit line between each item here), and with more insight into the non-Git-based history of the project (though I'm starting from there to refresh my memory about the exact timeframe for this stuff).

## May 2013

@stuartpb begins work on a password management project (blot.pw), which includes [a "sites.yaml" file](https://github.com/blotpass/blot.pw/commit/f581afc5bf3a3b431750b4f421e1a0c0bd5b1eb7) that documents the password reset and change links for a handful of websites, as well as rules for a few of them (alongh with some documentation of HTTPS support).

## October 2013

Having added a few more sites to the list and realizing that this undertaking deserves its own project, the sites.yaml file [is removed](https://github.com/blotpass/blot.pw/commit/38b22a187043448919ff1a8b1f3201a071e37f6f) from the blot.pw project and [re-introduced](https://github.com/opws/domainprofiles/commit/f681482f5174148d18612010e82e36699c574ce9) as a set of YAML files in a new "domainprofiles" repository under the [opensets](https://github.com/opensets) organization.

Contrary to the flat-file-with-domains-as-keys approach of the monolithic sites.yaml, data in domainprofiles is initially organized as individual files under directories by [public suffix](http://publicsuffix.org/) (so, for example, GitHub's profile would be under "com/github.yaml").

There's no testing, and there isn't even really a well-defined schema. The most basic fields are documented in README.md, but data beyond those fields is documented in an ad-hoc fashion, with representations for more complex information invented on the fly, sometimes even inconsistently with previous representations for the same kind of info.

## January 2014

A [Gruntfile](https://github.com/opws/domainprofiles/commit/6bdc8936a5e6d0399d6769a058368e29c329dd78) to compile all profiles into a single JSON flatfile is written, followed shortly behind by a [test script](https://github.com/opws/domainprofiles/commit/f6a689be5385c237b049c24098fdafcc731aa83e) that verifies that all files parse as valid YAML, and fit the correct naming convention (avoiding forgotten file extensions or redundant domain suffixes).

Travis CI integration is introduced alongside the tests, and changes [start being vetted via pull request](https://github.com/opws/domainprofiles/pull/1) instead of just tossing them directly onto the tip of master as they were done before.

The [first issue](https://github.com/opws/domainprofiles/issues/2) on the project is filed, kicking off the first [major refactor for consistency and extensibility](https://github.com/opws/domainprofiles/commit/6c4aec2f22bf5efdc29720a7c8a574686962d72c).

The "yaml" directory containing all profiles is [renamed "profiles"](https://github.com/opws/domainprofiles/commit/fb8a6740da661231a736f9777c45253a75e342a2), because `"yaml" is redundant and not descriptive of the content`.

The CONTRIBUTING.md [is added](https://github.com/opws/domainprofiles/commit/edbf6ce3203096d5fa842785a0bbed453ac0eb78), along with an update to the documentation to make it more closely reflect the new profile structure.

## February 2014

Fields for documenting password "must contain" requirements [are added](https://github.com/opws/domainprofiles/commit/1285423704d76e5b5c0d48f888d9aad79be3df18), along with more consistency around black/whitelisting.

`username.remind` is changed to [more closely resemble the fields of `password`](https://github.com/opws/domainprofiles/commit/6de1d23f4344c99429a9d2e68fa455d6f6a90a4e).

## April 2014

More fields commonly seen in profiles are documented in README.md, including `register`, `login`, and `questions` ("register" and "login" having been previously "documented" in the form of [issue #3](https://github.com/opws/domainprofiles/issues/3)).

## June 2014

Captcha, usability, and reauth fields are [documented and made consistent across profiles](https://github.com/opws/domainprofiles/commit/961b6e3df00febfa74716d941fabb0541480f87d) (though, since there's nothing in place to *verify* that profiles fit the schema as documented, mistakes [still pop up from time to time](https://github.com/opws/domainprofiles/commit/12985ed4bfd5bea7d1f6693946cb7ca6fbd9f458)).

## October 2014

[More fields are documented in README.md](https://github.com/opws/domainprofiles/commit/2d3897058219ae7ffb5e356d4ae93fcc0c6ed13a), and [the full path to each field is used in the headings instead of implying them via nesting](https://github.com/opws/domainprofiles/commit/57ef6145ed03d31f85b1a186f2fa6c08c7e11d6f).

"register" and "login" are added as [part of the template in CONTRIBUTING.md](https://github.com/opws/domainprofiles/commit/9689938f77521a571307aa6f6af91d6d16567208).

An issue is raised about [many profiles having a value of `token` for `password.reset.response`](https://github.com/opws/domainprofiles/issues/4), which isn't very useful. This kicks off a series of reviews that won't fully come to be resolved until the issue is finally closed in February 2017.

## February 14, 2015 (Valentine's Day)

Probably the most significant leap in the project's history to date:

- Badges for [test status](https://github.com/opws/domainprofiles/commit/30e86573b23251a3db077b032ce1281b5d506cb0) and [Gitter](https://github.com/opws/domainprofiles/commit/0fde53b47de92779efe2fad64e37f3eac847ec90) are added.
- Field documentation is [moved out of README.md](https://github.com/opws/domainprofiles/commit/9eb6df5ccc4f3155fafb455d24cee315b0b39a1a) and into its own file, docs/fields.md.
- **[A test is added to verify that profiles only contain documented fields.](https://github.com/opws/domainprofiles/commit/608a1d8650415dac6e6b3f99b8e92f06083c8bcc)** This leads to *several* fields that were not previously documented (or documented correctly) getting added to the documentation, as well as catching several profiles that were broken in some way.

As this isn't a proper schema validation, it doesn't catch *all* incorrect uses of a field, but it catches enough to make the whole database consistent for the first time.

## March 2015

In light of how frustrating it was to deal with many different, inconsistently-authored, and increasingly out-of-date profiles, especailly in the face of increasingly-high standards for what a profile should contain, **the `reviewed` field [is introduced](https://github.com/opws/domainprofiles/commit/f827dc71a6df03b1d808434b6f1c0386c6a3387e)** (and quickly [extended to `reviewed.date`](https://github.com/opws/domainprofiles/commit/1f012eddf0e1f11a1bb7374fc2b8fc942120d9ba)).

`password.reset.response` is split into an object containing `body` (the old value of the field) and `sender` (arguably the more useful information to record).

The versioning scheme is laid out in [issue #7](https://github.com/opws/domainprofiles/issues/7), and the content policy is described by [issue #9](https://github.com/opws/domainprofiles/issues/9).

[Issue #10](https://github.com/opws/domainprofiles/issues/10) is opened to discuss documenting login persistence.

The topic of localizing profiles is broached with [issue #12](https://github.com/opws/domainprofiles/issues/12).

A first design for a planned API is laid out with [issue #13](https://github.com/opws/domainprofiles/issues/13).

## April 2015

The awkward field `password.reset.token.reset`, and its accompanying stopgap documentation, [is removed](https://github.com/opws/domainprofiles/commit/15e799514878e4c5999bb4d82dc03d6835503962).

**[Issue #19](https://github.com/opws/domainprofiles/issues/19) is opened, calling for a review of all existing profiles.** The expectation is that reviewing profiles at a casual pace, one or two at a time in spare moments, will end up with all profiles being reviewed eventually, at which point a review date can be mandated for *all* profiles.

The reality is that, by the beginning of February 2017, only 38 profiles will have a `reviewed.date` field, many of which were introduced *after* this issue was filed. [Skip ahead](#february-2017) if you want to know how that was resolved.

Three more issues discussing prospective field extensions [are opened](https://github.com/opws/domainprofiles/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3A%22new%20fields%22%20created%3A2015-04).

## June 2015

The MIT license that the repo was initialized with (almost reflexively) is [replaced with the more-properly-suited Open Database License](https://github.com/opws/domainprofiles/commit/c797c35dbcc9731ae8c3c879b0e05cd554910709).

Travis CI is [replaced with Circle CI](https://github.com/opws/domainprofiles/commit/7b06d66f3b27ee62352847e3bc9ef85c9bd1dc22).

Fields for session invalidation on password *change* [are added](https://github.com/opws/domainprofiles/commit/f59e648e211021888c50d5337a79a482f270e529).

Usability fields are [split into objects](https://github.com/opws/domainprofiles/commit/41c0f48b9799d44558c6a9ce54e298c25e95e109), closing [issue #15](https://github.com/opws/domainprofiles/issues/15) from April.

Third-party login providers are [moved from `login.thirdparty` to `thirdparty.auth.providers`](https://github.com/opws/domainprofiles/commit/825a943c3fc4f9aa89de19a2c13f73d29a082a26), per [issue #31](https://github.com/opws/domainprofiles/issues/31).

An issue is opened [calling for use cases](https://github.com/opws/domainprofiles/issues/50) to guide the schema going forward.

[Many other issues are opened](https://github.com/opws/domainprofiles/issues?utf8=%E2%9C%93&q=is%3Aissue%20created%3A2015-06), ranging in their concerns from profile fields to better tooling.

## January 2016

GitHub having introduced [protected branches](https://github.com/blog/2051-protected-branches-and-required-status-checks) in September 2015, the `master` branch is officially given "protected" status, will all future changes having to pass through CI in a pull request first.

Work begins on making profiles more clean-cut, less hairy:

- For simplicity, profiles are [moved out of their public-suffix directories](https://github.com/opws/domainprofiles/commit/25f2ff82c2573f0b37b1ec47a62f930300621999) and into the main `profiles` directory, with the full domain in the file name, [as originally suggested in June](https://github.com/opws/domainprofiles/issues/44).
- The poorly-documented `profile.fields`, only used in one profile, [is dropped](https://github.com/opws/domainprofiles/commit/924fc056cb16079db6d2e9577cc9243148552cb3) until it can get some proper thought and attention (see [issue #6](https://github.com/opws/domainprofiles/issues/6)).
- The `platform` field is dropped (along with its accompanying platform-profiles), under similar reasoning (see [issue #5](https://github.com/opws/domainprofiles/issues/5)).
- The `https` field documenting HTTPS support is [also dropped](https://github.com/opws/domainprofiles/commit/93aaeb2d97fe08914ecbd44b48ea99d0491579f9), as there are tools that can give better automated analysis on-demand.

## February 2016

The template in CONTRIBUTING.md [gains a `reviewed.date` example](https://github.com/opws/domainprofiles/commit/42b23509b488a1624ff2a9a1c87cc625d04002c9), replacing the now-removed `https` field.

Fields for session invalidation on password *reset* [are added](https://github.com/opws/domainprofiles/commit/42b23509b488a1624ff2a9a1c87cc625d04002c9), and the values for password *change* are [accordingly tweaked to match](https://github.com/opws/domainprofiles/commit/d0addf4bd633515dc5e26a4cb1afd2c3131ea271) (with the "yes" value changing to the more-descriptive "own").

For consistency, [email usability is changed to "single" and "double"](https://github.com/opws/domainprofiles/issues/65) instead of "once" and "twice".

A number of small details in password reset are encapsulated in the `password.reset.steps` structure described in [issue #70](https://github.com/opws/domainprofiles/issues/70). Extensions to this design continue for months, eventually expanding into issue #120 in May.

## March 2016

[Three more issues](https://github.com/opws/domainprofiles/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3A%22new%20fields%22%20created%3A2016-03) proposing new fields are opened.

[Issue #100, "Roadmap"](https://github.com/opws/domainprofiles/issues/100), is opened, calling for the creation of this very history document (among other things).

## April 2016

The `name` field is added to testing to be [required on all profiles](https://github.com/opws/domainprofiles/commit/43959e4d71263fe1dcfb636035d65dd36d3c7372).

## May 2016

[GitHub having introduced merge squashing as a feature for pull requests at the beginning of April](https://github.com/blog/2141-squash-your-commits), this is changed to be the new default for merging to `master` (with merge commits being disabled).

A proposal to [basically convert `password.reset` into a structure resembling `password.reset.steps` (issue #120)](https://github.com/opws/domainprofiles/issues/120) is introduced. This consumes most thinking about structuring password reset profiling for the rest of the year.

## November 2016

The increasingly-hairy list-of-arbitrary-step-objects-to-represent-all-kinds-of-password-reset structure proposed in issue #120 is abandoned, in favor of a much more straightforward `password.reset.flow` structure, which only describes the most conventional kind of password reset, and more esoteric reset mechanisms (such as having a random password issued) going under *different structures altogether*, as described in [issue #127](https://github.com/opws/domainprofiles/issues/127).

`password.reset.steps` itself [is reverted](https://github.com/opws/domainprofiles/issues/127#issuecomment-258586161): different concerns are now split into different sub-fields with more information under `password.reset.flow`. Expiration, for instance, is refactored as an `expire` field on any step that can influence expiration.

## February 2017

stuartpb designates this as his Project of the Month for February 2017.

The project is moved out of the opensets organization and into a new dedicated "opws" organization, opws.org is registered, and the logo is drawn.

This history document is created to track the major movements in the project so far.

Every profile that has been written up to this point without a `reviewed.date` is scheduled to be reviewed over the course of February (portioned out to no more than five a day), so that [the biggest blocking issue to the first numbered release](https://github.com/opws/domainprofiles/issues/19) can be resolved.

**[A lot of stuff happens.](https://github.com/opws/domainprofiles/issues?utf8=%E2%9C%93&q=updated%3A2017-02)** More than [all project activity prior to February 2017 combined](https://github.com/opws/domainprofiles/issues?utf8=%E2%9C%93&q=updated%3A%3C2017-02-01), in fact.