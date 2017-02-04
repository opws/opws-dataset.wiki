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

The "yaml" directory is [renamed "profiles"](https://github.com/opws/domainprofiles/commit/fb8a6740da661231a736f9777c45253a75e342a2), because `"yaml" is redundant and not descriptive of the content`.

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

The `reviewed` field [is introduced](https://github.com/opws/domainprofiles/commit/f827dc71a6df03b1d808434b6f1c0386c6a3387e) (and quickly [extended to `reviewed.date`](https://github.com/opws/domainprofiles/commit/1f012eddf0e1f11a1bb7374fc2b8fc942120d9ba)).

`password.reset.response` is split into an object containing `body` (the old value of the field) and `sender` (arguably the more useful information to record).

The versioning scheme is laid out in [issue #7](https://github.com/opws/domainprofiles/issues/7), and the content policy is described by [issue #9](https://github.com/opws/domainprofiles/issues/9).

The topic of localization is broached with [issue #12](https://github.com/opws/domainprofiles/issues/12).

A first design for a planned API is laid out with [issue #13](https://github.com/opws/domainprofiles/issues/13).

## April 2015

Usability fields are [split into objects](https://github.com/opws/domainprofiles/issues/15) instead of being clumsy token strings.

The awkward field `password.reset.token.reset`, and its accompanying stopgap documentation, [is removed](https://github.com/opws/domainprofiles/commit/15e799514878e4c5999bb4d82dc03d6835503962).

[Issue #19](https://github.com/opws/domainprofiles/issues/19) is opened, calling for a review of all existing profiles. It turns out that this is really difficult, and it's still *far* from done.

## June 2015

The MIT license that the repo was initialized with (almost reflexively) is [replaced with the more-properly-suited Open Database License](https://github.com/opws/domainprofiles/commit/c797c35dbcc9731ae8c3c879b0e05cd554910709).

Fields for session invalidation [are added](https://github.com/opws/domainprofiles/commit/f59e648e211021888c50d5337a79a482f270e529).

## And more...

*It's three in the morning right now, so I'm going to cut this here and document the rest after I wake up tomorrow.*