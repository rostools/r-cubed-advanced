# Changelog

Since we follow [Conventional
Commits](https://decisions.seedcase-project.org/why-conventional-commits/) when
writing commit messages, we're able to automatically create formal "releases" of
the workshop based on the commit messages. Releases in the context of workshops
are when changes occur to the Quarto files that end up on the website (or
anything else that directly impacts how people view or interact with the
website). The releases are also published to Zenodo for easier discovery,
archival, and citation purposes. We use
[Cocogitto](https://decisions.seedcase-project.org/why-semantic-release-with-cocogitto/)
to be able to automatically create these releases, which uses
[SemVar](https://semverdoc.org) as the version numbering scheme, and [Git
Cliff](https://decisions.seedcase-project.org/why-changelog-with-git-cliff/) to
generate the changelog based on the commit messages.

Because releases are created based on commit messages, a new release is created
quite often---sometimes several times in a day. This also means that any
individual release will not have many changes within it. Below is a list of the
releases we've made so far, along with what was changed within each release.

Commits from bots, like `dependabot` or `pre-commit-ci`, are not included in the
changelog.

## [3.0.0](https://github.com/rostools/r-cubed-advanced/compare/2.2.11..3.0.0) - 2026-12-11

### ✨ Features

- Add 404 page
  ([da0c7e7](https://github.com/rostools/r-cubed-advanced/commit/da0c7e72ae4e5d34cba11db5def0358b9301ed25))

- Build to PDF via Typst
  ([4aef8b7](https://github.com/rostools/r-cubed-advanced/commit/4aef8b76fb0e6c48f5963f192006f33e4fbc157f))

- Add paragraph about confusion and learning
  ([4509605](https://github.com/rostools/r-cubed-advanced/commit/4509605b0c6201461308f7df40fb73afeea3181d))

- Link to FAQ for install issues, closes #323
  ([33d3948](https://github.com/rostools/r-cubed-advanced/commit/33d39480333e17eb6dc934734542fda794e52805))

- Clarify to update by installing again, closes #324
  ([249f9e0](https://github.com/rostools/r-cubed-advanced/commit/249f9e04465e9457d9b1ff66688e30a252533860))

- Clarify in syllabus we do not do cleaning
  ([dfc15f8](https://github.com/rostools/r-cubed-advanced/commit/dfc15f87ed8e1a107d2f80ac42359a399fceae07))

- Add section to commit to Git after downloading data
  ([4a52e87](https://github.com/rostools/r-cubed-advanced/commit/4a52e87e1bebe8c6f6f05452fbfc008b001e1563))

- Use two Quarto docs, sandbox and report. Closes #334
  ([a5360e0](https://github.com/rostools/r-cubed-advanced/commit/a5360e050e263b9c747f8e38bbd082532ee8457c))

- Ignore targets `meta` file, not relevant. Closes #369
  ([02a4948](https://github.com/rostools/r-cubed-advanced/commit/02a494872cb0909b9c27d41591cb62a409655ee5))

- Update Quarto theme, with new logo as cover image
  ([5a64de4](https://github.com/rostools/r-cubed-advanced/commit/5a64de4e15d8f75fe9a908d7a5926a3ff249e7a9))

- Clarify that data should be clean for analysis
  ([1481773](https://github.com/rostools/r-cubed-advanced/commit/14817733846f93c2a313dbfc8769c5b2b37dc0d2))

- Add functions as examples of "irregular" targets
  [#412](https://github.com/rostools/r-cubed-advanced/pull/412)
  ([8e39498](https://github.com/rostools/r-cubed-advanced/commit/8e3949805a0e05bf07cce2d3db6bc2456b97bbaa))

### 🐛 Fixes

- Remove use of `fa` shortcode, fails with Typst
  ([3c9879e](https://github.com/rostools/r-cubed-advanced/commit/3c9879edc6dcb3019991dc4157d0ddc9047c1ff6))

- Set R version to 4.5 in install instructions
  ([50f5e27](https://github.com/rostools/r-cubed-advanced/commit/50f5e2711d22b62018fd51bff249b8f5e2c2b931))

- Do end of workshop survey after lunch, closes #314
  ([cd5e3f8](https://github.com/rostools/r-cubed-advanced/commit/cd5e3f8f464e83a398bf998d14197cefa9c85959))

- Hide jarl-ignore-file comment in output
  ([cd0b386](https://github.com/rostools/r-cubed-advanced/commit/cd0b38684f36b01d6a4cf35bdcb3889cd504d4e1))

- Correct variable to `keybind.git`
  ([818107e](https://github.com/rostools/r-cubed-advanced/commit/818107ebb8d687568bc2e52a691036803cc25a3a))

- Correct spelling of header
  ([dce358e](https://github.com/rostools/r-cubed-advanced/commit/dce358e431c428e0ef16a9cc57271e77d597bf99))

- Minor edits during pre-workshop tasks proofreading
  ([7af0495](https://github.com/rostools/r-cubed-advanced/commit/7af049525be1e3440a1e2032fd1b3aa51ce08fba))

- Add data as resources to add to website
  ([ec544cb](https://github.com/rostools/r-cubed-advanced/commit/ec544cb8996466b734c357e5ef00eed827ae4dd1))

- Correct survey links
  ([6a185b1](https://github.com/rostools/r-cubed-advanced/commit/6a185b16964321510d86a8eee1931b75f0663d9f))

- Use `\_` in equation `$$` to use a literal `_`
  ([d8e6452](https://github.com/rostools/r-cubed-advanced/commit/d8e6452637b252dfd585d1d164e6c0bb9fb09aa7))

- Remove use of `code-summary` and `code-fold` in solutions
  ([bce8207](https://github.com/rostools/r-cubed-advanced/commit/bce820701af30dd5bb888e076f42da8f43ce9adb))

- Remove additional `{{` from installing the programs MacOS section
  [#395](https://github.com/rostools/r-cubed-advanced/pull/395)
  ([ff7c049](https://github.com/rostools/r-cubed-advanced/commit/ff7c0496ecbace312f3b10ed86f64d3951960efb))

- Correct pipeline session titles in syllabus
  [#394](https://github.com/rostools/r-cubed-advanced/pull/394)
  ([15237ad](https://github.com/rostools/r-cubed-advanced/commit/15237ad1b8ea0c36c0e9b93b5c32e16155304026))

- Use `deparse()` not `format()` for formulas
  ([4d8b804](https://github.com/rostools/r-cubed-advanced/commit/4d8b804460b3165ab523f20358697092030ce3a5))

- Include `use_package` for stringr in solution
  ([b49e906](https://github.com/rostools/r-cubed-advanced/commit/b49e9064f5b2fc01f876649ded60fca688c9d909))

- Correct reference listing
  ([8448327](https://github.com/rostools/r-cubed-advanced/commit/84483272131fafed0c76744cd295b81024314b3b))

- Remove additional `{{` from installing the programs MacOS section
  [#395](https://github.com/rostools/r-cubed-advanced/pull/395)
  ([8b3aebf](https://github.com/rostools/r-cubed-advanced/commit/8b3aebfc5a1062deed90f547bda74830518f1892))

- Correct pipeline session titles in syllabus
  [#394](https://github.com/rostools/r-cubed-advanced/pull/394)
  ([def0ef9](https://github.com/rostools/r-cubed-advanced/commit/def0ef9b8f82f09f539669cebfe49a70408f0e78))

- Use `deparse()` not `format()` for formulas
  ([9037d0b](https://github.com/rostools/r-cubed-advanced/commit/9037d0bd04649bdf42022777d6e49533bf865949))

- Include `use_package` for stringr in solution
  ([9279351](https://github.com/rostools/r-cubed-advanced/commit/9279351d708ee880c69b070197e3ed7a8e8210a7))

- Correct reference listing
  ([9a56dca](https://github.com/rostools/r-cubed-advanced/commit/9a56dca75c38c9482ef640e48d37f05e8b5356c7))

- Include references header in `download-data.qmd`
  ([d2708bc](https://github.com/rostools/r-cubed-advanced/commit/d2708bc07c65341ff04138232957639df97e4ecc))

- Typo `than` to `then` in `download-data.qmd`
  [#400](https://github.com/rostools/r-cubed-advanced/pull/400)
  ([0fcfc89](https://github.com/rostools/r-cubed-advanced/commit/0fcfc89b98c4a63aeaf58b31b739f370601a3c37))

- Add tidyverse for them already in project work
  ([88cc533](https://github.com/rostools/r-cubed-advanced/commit/88cc533345cfa8c98aef455c1e2149f643cf4928))

- Minor proofreading edits of pre-workshop and pipeline session
  [#402](https://github.com/rostools/r-cubed-advanced/pull/402)
  ([69e07f9](https://github.com/rostools/r-cubed-advanced/commit/69e07f9443dffc5cdb0c1196fc73a88b1d8720fb))

- Update numbers from running `tar_make()`
  ([ff5d18a](https://github.com/rostools/r-cubed-advanced/commit/ff5d18a3596d9905d0fd8b6f0b36416b956bf319))

- Correct task to `use_package()` for all packages
  ([73ed435](https://github.com/rostools/r-cubed-advanced/commit/73ed435285d34a02386818e2b2da01db00c89f1f))

- Remove `eval: false` for visualization session
  ([e03da34](https://github.com/rostools/r-cubed-advanced/commit/e03da340e6ee53981b46dc3378cbb18c815b8071))

- Remove uses of `metabolite` from visualize session
  ([42c3c61](https://github.com/rostools/r-cubed-advanced/commit/42c3c6162b5c8b250a7123cb1ecb5da95d0a9223))

- Correct old text from many models session
  ([793ae1e](https://github.com/rostools/r-cubed-advanced/commit/793ae1ecc4460326ba9ca2f422cab434b9053fae))

- Wrap long formula to fit screen
  ([054a2df](https://github.com/rostools/r-cubed-advanced/commit/054a2df5cb5bd23081a059e57402e071ad765147))

- Correct underscore in formula
  ([0a80bae](https://github.com/rostools/r-cubed-advanced/commit/0a80bae472d45ecd7ebe05015c79ef520fae9fd1))

- Clarify instructions for last exercises in many models
  ([31991d9](https://github.com/rostools/r-cubed-advanced/commit/31991d926e9e1ceb2e11a1284be04eee6e50a602))

### ♻️ Refactor

- Update install instructions from template
  ([e1e65f1](https://github.com/rostools/r-cubed-advanced/commit/e1e65f1be8f328793017b4393cf755ecf5a9a1af))

- Minor edits to "reading website" section from template
  ([0a1f3df](https://github.com/rostools/r-cubed-advanced/commit/0a1f3df1a455585f9b093bc5df7496a3682e624e))

- Update include files from template
  ([cc4c547](https://github.com/rostools/r-cubed-advanced/commit/cc4c547d69517f144c0a755a03afb214e99a5c4f))

- Minor edits from template
  ([93e5823](https://github.com/rostools/r-cubed-advanced/commit/93e5823a1865aa8c9e82b256406cae2e214e1bfa))

- Revise learning design from template
  ([75f0d42](https://github.com/rostools/r-cubed-advanced/commit/75f0d423f1b674d77d9768fa45ffdde030c71337))

- Minor edits to pre-workshop task overview from template
  ([6802617](https://github.com/rostools/r-cubed-advanced/commit/6802617cad5e8aa0e2ee567d79eaa4d492d62973))

- Edit landing page during proofreading
  ([7e646cc](https://github.com/rostools/r-cubed-advanced/commit/7e646cc30544e31879dbe58b1dcafc7145d6b273))

- Edits to syllabus during proofreading
  ([eed60a5](https://github.com/rostools/r-cubed-advanced/commit/eed60a52777248a257c53c482b620eabe33ba63a))

- Improve and clarify program install instructions
  ([e4f99a7](https://github.com/rostools/r-cubed-advanced/commit/e4f99a75c187892787fb2ce23a64f5693bdead14))

- Switch to CV risk data for "download data" tasks, closes #329
  ([2e70b6c](https://github.com/rostools/r-cubed-advanced/commit/2e70b6c541166f12d74bac951fec6b874d5b617a))

- Edits to pre-workshop task sections during proofreading
  ([7fcb5ed](https://github.com/rostools/r-cubed-advanced/commit/7fcb5ed4243a65dfb4ffe42aa07dfa80343fa356))

- Edit pre-workshop survey page during proofreading
  ([b974342](https://github.com/rostools/r-cubed-advanced/commit/b974342bccacd2043c01d44e16fa88a44c57ce94))

- Rename task to be "Setup GitHub", not "connect"
  ([f05c19e](https://github.com/rostools/r-cubed-advanced/commit/f05c19e57df1c9cf1c09365eefe24e053b45314c))

- Edit intro during proofreading, switch to CV risk data
  ([2a3c45c](https://github.com/rostools/r-cubed-advanced/commit/2a3c45c0cf124bbcc87643c7ef30c73d4af143c1))

- Move "connect to GitHub" into pre-workshop tasks, closes #298, closes #325
  ([968d540](https://github.com/rostools/r-cubed-advanced/commit/968d54019789fa6881f88c54a1abf138349c2fc8))

- Simplify setup Git tasks a bit more
  ([209f538](https://github.com/rostools/r-cubed-advanced/commit/209f538d797dc10e298a26aecb049c5fb8dd96c8))

- Simplify dependency session, closes #331
  ([e2440a3](https://github.com/rostools/r-cubed-advanced/commit/e2440a31e736e5f401763c94099f63aa8307ee90))

- Remove use of Canonical Markdown Mode, closes #245
  ([b22cda7](https://github.com/rostools/r-cubed-advanced/commit/b22cda745764ce5024712bd60af66fbef0701463))

- **breaking** Remove stats modeling section, not needed
  ([fdcebfa](https://github.com/rostools/r-cubed-advanced/commit/fdcebfa3f1410cdc7f676cfffe9047c55baf1a16))

- Remove "star us" callout, not needed
  ([9f119f6](https://github.com/rostools/r-cubed-advanced/commit/9f119f64e34e6007028377238b8cd324a6114272))

- **breaking** Switch dataset in pipeline setup session
  ([0289fc2](https://github.com/rostools/r-cubed-advanced/commit/0289fc28242200158322b0fc81ff7d1e83047279))

- Use CV risk data and focus more on design in pipelines setup
  ([6ea27d4](https://github.com/rostools/r-cubed-advanced/commit/6ea27d4703b3f4a93836179dbf6472d2e73f9be6))

- **breaking** Use CV risk dataset and simplify pipeline outputs session
  ([30dc61f](https://github.com/rostools/r-cubed-advanced/commit/30dc61f7d6dab49841661819d2e398ac4dabe9d8))

- **breaking** Reduce stats theory and use CV risk data one model session
  ([e6e5656](https://github.com/rostools/r-cubed-advanced/commit/e6e5656f74586a0b737686d5e156eb4a93f5edcc))

- Use `markdown` chunk to show text to add
  ([5a837b5](https://github.com/rostools/r-cubed-advanced/commit/5a837b57f2cd0922ef0f3ef5e9eddbfd3c2178cd))

- Edit for simpler and shorter big picture section
  ([28e2eaf](https://github.com/rostools/r-cubed-advanced/commit/28e2eaf1085599c84a9230a766563f70725459ef))

- Add conventional logistic model notation
  [#397](https://github.com/rostools/r-cubed-advanced/pull/397)
  ([3a60168](https://github.com/rostools/r-cubed-advanced/commit/3a60168488b40b9f987b967ee2783f34f77d4950))

- Use callout title instead of italics in Installing the programs
  [#396](https://github.com/rostools/r-cubed-advanced/pull/396)
  ([570ea60](https://github.com/rostools/r-cubed-advanced/commit/570ea609ce45b636bd4d30410b0a0734825c698d))

- Include R formula notation for example model
  ([d0a18b7](https://github.com/rostools/r-cubed-advanced/commit/d0a18b7251982b6325b8a954f3d7ad53b9b111e1))

- Edit minor fixes to build one model
  ([dae7dd9](https://github.com/rostools/r-cubed-advanced/commit/dae7dd9ed9cb6343c4d60278438e794effdd3907))

- **breaking** Major update to many models session
  ([00af232](https://github.com/rostools/r-cubed-advanced/commit/00af232a7dbe437a534dcb490ceb88ef3300e15b))

- Use `markdown` chunk to show text to add
  ([f8cdbce](https://github.com/rostools/r-cubed-advanced/commit/f8cdbce317039f300fc595faf6b02f9a0ffd2500))

- Edit for simpler and shorter big picture section
  ([2947797](https://github.com/rostools/r-cubed-advanced/commit/2947797e698ae7696e9f7002c1f748b7a7e0576a))

- Use callout title instead of italics in Installing the programs
  [#396](https://github.com/rostools/r-cubed-advanced/pull/396)
  ([7fd6f71](https://github.com/rostools/r-cubed-advanced/commit/7fd6f7108a9f1e06ee3f2b8a07b084a2c1ceb630))

- Include R formula notation for example model
  ([c12e786](https://github.com/rostools/r-cubed-advanced/commit/c12e78632d8086a80e48035cf1c52ec100cdb363))

- Edit minor fixes to build one model
  ([51ab1e1](https://github.com/rostools/r-cubed-advanced/commit/51ab1e18911ed8d21ddbb034048acb65c138ecdc))

- **breaking** Major update to many models session
  ([44bf27d](https://github.com/rostools/r-cubed-advanced/commit/44bf27d294f3456875647a6a75e6ea1e5cf05e14))

- Edit introduction slides during proofreading phase
  ([c0740d0](https://github.com/rostools/r-cubed-advanced/commit/c0740d0157e95b23b611a86a001165745d231755))

- Switch project work data and simplify tasks
  ([881ac1d](https://github.com/rostools/r-cubed-advanced/commit/881ac1dc365fa7a08cb6c648990b4262681f0991))

- Simplify the social discussion activities
  ([c452869](https://github.com/rostools/r-cubed-advanced/commit/c4528696455cddaf7cdbb1b90ed905f47ea2829d))

- Text edits and additions to pipeline setup session
  [#401](https://github.com/rostools/r-cubed-advanced/pull/401)
  ([f7daad0](https://github.com/rostools/r-cubed-advanced/commit/f7daad0c7d0afedccb72f8ba73aa65d0344e4028))

- Align to use "teacher" instead of "instructor"
  [#404](https://github.com/rostools/r-cubed-advanced/pull/404)
  ([b0af008](https://github.com/rostools/r-cubed-advanced/commit/b0af008439e3898afc92e1a050edaee64debd0dc))

- Simplify learning objectives for pipelines setup
  [#407](https://github.com/rostools/r-cubed-advanced/pull/407)
  ([384e1a3](https://github.com/rostools/r-cubed-advanced/commit/384e1a3d9b0379139ba9fca8ad9fa08e0b6cbbf0))

- Simplify text in pipelines setup section
  [#405](https://github.com/rostools/r-cubed-advanced/pull/405)
  ([1cef68d](https://github.com/rostools/r-cubed-advanced/commit/1cef68d0c94dedbcc0df944bf6dd35cd9a550176))

- Simplify sentence in dependency session
  [#409](https://github.com/rostools/r-cubed-advanced/pull/409)
  ([f542f5e](https://github.com/rostools/r-cubed-advanced/commit/f542f5e3453882d8a9065401f86ff060f2af6ad6))

- **breaking** Switch to CV risk data in visualise session
  ([dc3eb36](https://github.com/rostools/r-cubed-advanced/commit/dc3eb3658adb938fa12f8475d17774fb44ac8a10))

- Review project work session
  [#414](https://github.com/rostools/r-cubed-advanced/pull/414)
  ([4c43876](https://github.com/rostools/r-cubed-advanced/commit/4c4387624df2327b29dcace2d10a918fe58f4c23))

### 📝 Documentation

- Update community health files
  ([1ba974b](https://github.com/rostools/r-cubed-advanced/commit/1ba974b485a3856ffa09f3c062d4d383a69552c7))

- Rebuild README after updates from template
  ([8bce643](https://github.com/rostools/r-cubed-advanced/commit/8bce6434681a9961c32b225cf57dd6b0384b7119))

- Rephrase research questions
  [#398](https://github.com/rostools/r-cubed-advanced/pull/398)
  ([5eeb5f3](https://github.com/rostools/r-cubed-advanced/commit/5eeb5f3c70a1a81699ab07cea56839aca0e9dc44))

- Add autofix workflow to badges
  ([3098090](https://github.com/rostools/r-cubed-advanced/commit/30980907d3890e917c8437de964ca5b284c9e2b7))

- Update contributors list
  ([3250476](https://github.com/rostools/r-cubed-advanced/commit/3250476c9bbd0a2dd61ebde70262ce8aa09c40eb))

- Add conventional logistic model notation
  [#397](https://github.com/rostools/r-cubed-advanced/pull/397)
  ([e1a9596](https://github.com/rostools/r-cubed-advanced/commit/e1a9596f15c69e14b19190a968404beb819b0dd7))

- Add autofix workflow to badges
  ([fc4a5a2](https://github.com/rostools/r-cubed-advanced/commit/fc4a5a21764b2a50efc43698fce5fa237dffb6b2))

- Update contributors list
  ([c51c526](https://github.com/rostools/r-cubed-advanced/commit/c51c5265c948b6887c3e8fd60d588a22e5e30a92))

- Add `Isabellvse` to contributors
  [#406](https://github.com/rostools/r-cubed-advanced/pull/406)
  ([cb9d857](https://github.com/rostools/r-cubed-advanced/commit/cb9d857106e07cec51fd78dff834e4dc795d56eb))

- Switch contributing doc to reference `prek.toml`
  ([53eff89](https://github.com/rostools/r-cubed-advanced/commit/53eff89b4a5f3cfcab7c377c57360a274e4d2dca))

### 💄 Styling

- Update Quarto theme
  ([9fbbe56](https://github.com/rostools/r-cubed-advanced/commit/9fbbe56ceb267b6ed4cd7b1141f2cd335657aaa2))

- Reformat Markdown in license file
  ([98dca40](https://github.com/rostools/r-cubed-advanced/commit/98dca40661f80307f8bdfef6a9e91d638986062a))

- Reformat Markdown
  ([a5307c0](https://github.com/rostools/r-cubed-advanced/commit/a5307c040f68494d039a5135ed40db28bff694b6))

- Reformat Markdown
  ([a774f5b](https://github.com/rostools/r-cubed-advanced/commit/a774f5b19ffd36f7f1c9ca3205cf432ba43f7095))

- Use diff blocks to clearly indicate new files and folders
  [#399](https://github.com/rostools/r-cubed-advanced/pull/399)
  ([a8fa47c](https://github.com/rostools/r-cubed-advanced/commit/a8fa47c68113ea369039f3bb17c1d456ace8f821))

### 👷 CI/CD

- Switch to using Cocogitto and git-cliff
  ([ca228a9](https://github.com/rostools/r-cubed-advanced/commit/ca228a93b356efe8c88f627912a355668520c65d))

- Add workflow to run checks
  ([b85507e](https://github.com/rostools/r-cubed-advanced/commit/b85507edc9ad1da486c2c34f0cf786a9ddbab87c))

- Switch away from reusable workflows
  ([3f3f659](https://github.com/rostools/r-cubed-advanced/commit/3f3f6591115be40a2e8edd34304ee2fd3d807806))

- Remove scope and assignee from Dependabot
  ([2b942f3](https://github.com/rostools/r-cubed-advanced/commit/2b942f3bd333d3d678b49b56ca4f14bceb82f7f7))

- Set to manual releases only
  ([8db1167](https://github.com/rostools/r-cubed-advanced/commit/8db11670570d6badfac2f5dec0a7cf7090c0e24f))

- Include install of R in website check
  ([306a076](https://github.com/rostools/r-cubed-advanced/commit/306a0768dcd2f2fa8ed6ef80abc8d7b66d6a4952))

- Add prek pre-commit to checks workflow
  ([f0a0343](https://github.com/rostools/r-cubed-advanced/commit/f0a03438308ff247e0dec5305e512c92803a0660))

- Include install of R in website check
  ([c1b0753](https://github.com/rostools/r-cubed-advanced/commit/c1b07536cf123df6913c004852c37c0165bd667d))

- Add prek pre-commit to checks workflow
  ([e05c3ac](https://github.com/rostools/r-cubed-advanced/commit/e05c3ac547c4b571e42df26ba3d2ac4da424a216))

- Fix release process from previous copy over
  ([2075bf5](https://github.com/rostools/r-cubed-advanced/commit/2075bf50c741c3a17fe80a665cab22c52ce4975d))

- Only check commits from last tag
  ([08b0477](https://github.com/rostools/r-cubed-advanced/commit/08b04770bf3a0f5dcb4aedbc859a84a62880ef29))

### 👩‍💻 Miscellaneous

- Rebuild `packages.bib` file
  ([bb55783](https://github.com/rostools/r-cubed-advanced/commit/bb55783121e380d50cb253031025413430066db3))

- Update pre-commits and moved `typos.toml` to `.config/`
  ([2c0cec7](https://github.com/rostools/r-cubed-advanced/commit/2c0cec770b28320a7befd458fe2e72248b593eb9))

- Add rumdl and panache config files
  ([4df84da](https://github.com/rostools/r-cubed-advanced/commit/4df84da06759d90ca267221e94a8eccee00af517))

- Add Lychee config file
  ([b5fb6f0](https://github.com/rostools/r-cubed-advanced/commit/b5fb6f005a4ef057f7a898aa5f544082842644d6))

- Update VS Code config files from template
  ([93681f4](https://github.com/rostools/r-cubed-advanced/commit/93681f44aa8342a099aee045418ee172dbde3483))

- Update various config files from template
  ([0b5f164](https://github.com/rostools/r-cubed-advanced/commit/0b5f1644dca4f9c4749e7475c598daf108b8af74))

- Update GitHub DevEx files from template
  ([f8f5218](https://github.com/rostools/r-cubed-advanced/commit/f8f52184ac13f75cedf07ae811148389e66b7fbb))

- Add community and zen-do identifiers to `.zenodo.json`
  ([0872e84](https://github.com/rostools/r-cubed-advanced/commit/0872e84da697a37716b97664c590d817cc2aa50e))

- Fix chmod for `DESCRIPTION`
  ([1e7b21f](https://github.com/rostools/r-cubed-advanced/commit/1e7b21fc74c7412c0b64fb89002029d770147f63))

- Updates to `_quarto.yml` from template
  ([4db5007](https://github.com/rostools/r-cubed-advanced/commit/4db5007e88498b0c97d9a8e9647b96f9d0d393b9))

- Minor edits to `justfile`
  ([4895a3b](https://github.com/rostools/r-cubed-advanced/commit/4895a3bc630794e25e637e500904a7bfc87ce431))

- Use `extend-exclude` with Panache to also use defaults
  ([265015c](https://github.com/rostools/r-cubed-advanced/commit/265015c83043c27d482ab6e500c19dd0f90462c4))

- Ignore slides with rumdl, they use different style
  ([1d7c03c](https://github.com/rostools/r-cubed-advanced/commit/1d7c03c623aa684a678aef2667053bac6b456644))

- Add `archive` R package to unpack `.rar` files
  ([19e7034](https://github.com/rostools/r-cubed-advanced/commit/19e7034756d96781a2b20e508844e72fa29d5d8f))

- Use new and tidier data for workshop
  ([3a84211](https://github.com/rostools/r-cubed-advanced/commit/3a842115808e0b91412ecb1de4dc9397a050abf2))

- Correct URLs from Lychee warnings
  ([9a10945](https://github.com/rostools/r-cubed-advanced/commit/9a10945cd76b3b5d45cbb2890aa01d0a44552e7d))

- Ignore Jarl lint warning, file is not actually empty
  ([d0f1460](https://github.com/rostools/r-cubed-advanced/commit/d0f146059e29bfd02a6750ecf31412e1039ae397))

- Forgot to delete this leftover file
  ([d57c97d](https://github.com/rostools/r-cubed-advanced/commit/d57c97d4f069ee4743307547644ba90963e90805))

- Regenerated `packages.bib` file
  ([05edc1b](https://github.com/rostools/r-cubed-advanced/commit/05edc1b6b8200f81db0d2cd786c0bd52d054f626))

- Ignore Zenodo and DOI URL checks
  ([e5d4411](https://github.com/rostools/r-cubed-advanced/commit/e5d4411ac8c1d0d1a0877873af62a07e999a8663))

- Comment out PDF build, currently fails
  ([c4dd748](https://github.com/rostools/r-cubed-advanced/commit/c4dd7481ded32f55cf3ce7fa1e9ebd5c42dedd2a))

- Set sessions to WIP until finished
  ([81566b7](https://github.com/rostools/r-cubed-advanced/commit/81566b727d0c3aa8de50387e60e94808956f9616))

- Update pre-commit versions
  ([f169366](https://github.com/rostools/r-cubed-advanced/commit/f1693665aea1bbe070082872ed7010361fee73ff))

- Regenerate `packages.bib` file
  ([3e572b3](https://github.com/rostools/r-cubed-advanced/commit/3e572b348bfef64b06ab1b3e2a166f66852393c4))

- Resolve merge conflicts
  ([7b7fb16](https://github.com/rostools/r-cubed-advanced/commit/7b7fb1671eb2a18863e23faecfb5eff23c4ca043))

- Ignore checking `r-universe.dev` URLs
  ([5e55e03](https://github.com/rostools/r-cubed-advanced/commit/5e55e032a8ef700250419ee2e0ea4711ad94e1b3))

- Set `freeze: auto` for faster local builds
  ([4723116](https://github.com/rostools/r-cubed-advanced/commit/472311628a44804609c7a28112a5812b36656cce))

- Merge from main
  ([04107f6](https://github.com/rostools/r-cubed-advanced/commit/04107f66121e258fea91ab691308f488c2f83f09))

- Update pre-commit hooks
  ([17437e9](https://github.com/rostools/r-cubed-advanced/commit/17437e97253090091263100b60452153f36d53cd))

- Remove R script with unused functions
  ([337908b](https://github.com/rostools/r-cubed-advanced/commit/337908b4f470bfb06b4eacfe90ef2979a14fcf52))

- Remove unused `purl-only` code chunks
  ([cf74669](https://github.com/rostools/r-cubed-advanced/commit/cf7466988014df3b948b9aa2b29bd82d35d360dc))

- Switch to use prek for pre-commit hooks
  ([6df6a51](https://github.com/rostools/r-cubed-advanced/commit/6df6a51cd56b19465e91e4f5f4b401535a6a4ff3))

- Fix code block label extraction via xml2
  ([d18eef3](https://github.com/rostools/r-cubed-advanced/commit/d18eef3c7499c7733d758d74a916c1130b692241))

- Rename workshop functions output Rscript
  ([7b171fb](https://github.com/rostools/r-cubed-advanced/commit/7b171fb7683e2a704460211bb706baf0338b3bc7))

- Pull changes from main branch
  ([08c8c64](https://github.com/rostools/r-cubed-advanced/commit/08c8c643942ca122ae416ecd12f4067df4a6952c))

- Switch to use prek for pre-commit hooks
  ([70cbd7c](https://github.com/rostools/r-cubed-advanced/commit/70cbd7ca48fcc3fb1545183b7e0989e0882a29ed))

- Fix code block label extraction via xml2
  ([9db0b2e](https://github.com/rostools/r-cubed-advanced/commit/9db0b2ed65c0b87f578c0109fef0ddbf9ca85f79))

- Rename workshop functions output Rscript
  ([c103f1c](https://github.com/rostools/r-cubed-advanced/commit/c103f1c7022a8e6416ebc3afb86a7fa9b507dfac))

- Update `references.bib` with new diabetes data citation
  ([09cfe08](https://github.com/rostools/r-cubed-advanced/commit/09cfe080245d3c54e82773774fd1808fc1cf828d))

- Pull updates from main
  ([74c9b90](https://github.com/rostools/r-cubed-advanced/commit/74c9b90112f74aeb9d80e63427274ce9c19ef9dc))

- Set chunk label with `new-function` to source correctly
  ([f892c93](https://github.com/rostools/r-cubed-advanced/commit/f892c93ef507b6a7622a572eaff4599a2b6ad974))

- Pull from main
  ([272ce63](https://github.com/rostools/r-cubed-advanced/commit/272ce63874a013af46ea9c3a4fa86f7eeb098e6e))

- Remove use of `gitmoji` in `.vscode` settings
  ([d440b95](https://github.com/rostools/r-cubed-advanced/commit/d440b952af13c4bdfbfe2216354a2de6dc891434))

## [2.2.11](https://github.com/rostools/r-cubed-advanced/compare/2.2.10..2.2.11) - 2025-12-04

### 🐛 Fixes

- *(sessions)* Clarify to make two targets in project work
  ([57f6b23](https://github.com/rostools/r-cubed-advanced/commit/57f6b23a40799ab1dcd2cf20d5ecd36863c3892e))

### 👩‍💻 Miscellaneous

- Always rebase when pulling
  ([0991b45](https://github.com/rostools/r-cubed-advanced/commit/0991b4564824121d36e41bef9669714628388f04))

## [2.2.10](https://github.com/rostools/r-cubed-advanced/compare/2.2.9..2.2.10) - 2025-12-04

### ♻️ Refactor

- *(sessions)* Build up results plot fully before filtering
  ([14287b2](https://github.com/rostools/r-cubed-advanced/commit/14287b24e060baf449b739b6baef41550a997957))

## [2.2.9](https://github.com/rostools/r-cubed-advanced/compare/2.2.8..2.2.9) - 2025-12-04

### 🐛 Fixes

- *(sessions)* Forgot to say to move `fit_all_models()` into `functions.R`
  ([5e36015](https://github.com/rostools/r-cubed-advanced/commit/5e3601546e4e556b0fb9e5d6efdc92144c33d898))

## [2.2.8](https://github.com/rostools/r-cubed-advanced/compare/2.2.7..2.2.8) - 2025-12-03

### ♻️ Refactor

- *(sessions)* Project is set up more for them, so don't need to do these steps
  ([8a81139](https://github.com/rostools/r-cubed-advanced/commit/8a811394f44c7da04a79920ca5d7eff03257c2ec))

## [2.2.7](https://github.com/rostools/r-cubed-advanced/compare/2.2.6..2.2.7) - 2025-12-03

### 🐛 Fixes

- *(sessions)* Need to include `tar_read()` in solution of vis exercise
  ([f5bd048](https://github.com/rostools/r-cubed-advanced/commit/f5bd048908cdc5a6aceefc21da1a649b459fae3f))

- *(sessions)* Small edits from review of project work
  ([e110a0e](https://github.com/rostools/r-cubed-advanced/commit/e110a0e0d4971785ad389e073e7e324d15388aee))

### ♻️ Refactor

- *(sessions)* Use `.by` argument instead of `group_by()`
  ([189bcc4](https://github.com/rostools/r-cubed-advanced/commit/189bcc4ab724c9625253538e9e4ec72c9e69ad72))

- *(sessions)* Need to convert scaled variable to `as.vector()`
  ([6d3f8b4](https://github.com/rostools/r-cubed-advanced/commit/6d3f8b4c75e3b38ae02a734f28d312adb5625ec9))

### 👩‍💻 Miscellaneous

- Update `packages.bib` file
  ([b250157](https://github.com/rostools/r-cubed-advanced/commit/b2501573fb80925dd59c47cef1b7595aeb64d048))

## [2.2.6](https://github.com/rostools/r-cubed-advanced/compare/2.2.5..2.2.6) - 2025-12-03

### ♻️ Refactor

- *(sessions)* Match header of extra exercise with others
  ([f8ad341](https://github.com/rostools/r-cubed-advanced/commit/f8ad3410235d899f35210b22df3f3c83678b187a))

## [2.2.5](https://github.com/rostools/r-cubed-advanced/compare/2.2.4..2.2.5) - 2025-12-03

### 🐛 Fixes

- *(sessions)* Use quotes, not backticks
  ([e0b7e8a](https://github.com/rostools/r-cubed-advanced/commit/e0b7e8a6b5a6f59e9bd15c7c1f87e2dc4058902f))

### ♻️ Refactor

- *(sessions)* Moved paragraph about odds ratio values down
  ([607ac19](https://github.com/rostools/r-cubed-advanced/commit/607ac198229edc8c498bbb75efa8ecdeda7676f0))

## [2.2.4](https://github.com/rostools/r-cubed-advanced/compare/2.2.3..2.2.4) - 2025-12-02

### 🐛 Fixes

- Forgot to include social page on sidebar
  ([d069581](https://github.com/rostools/r-cubed-advanced/commit/d06958189fa2afd7043e8faec76522fe9535df5f))

## [2.2.3](https://github.com/rostools/r-cubed-advanced/compare/2.2.2..2.2.3) - 2025-12-01

### 🐛 Fixes

- *(sessions)* Small edits during review of the many models session
  ([7a19948](https://github.com/rostools/r-cubed-advanced/commit/7a199486d109b38d491f7a7c7c21b3db347afef1))

## [2.2.2](https://github.com/rostools/r-cubed-advanced/compare/2.2.1..2.2.2) - 2025-12-01

### 🐛 Fixes

- *(sessions)* Don't eval chunks with `use_git_ignore()`
  ([ad7a607](https://github.com/rostools/r-cubed-advanced/commit/ad7a607da2ee7335df53f77ccb0e33d1ad45886e))

- *(sessions)* Small edits in building one model during review
  ([e05abf8](https://github.com/rostools/r-cubed-advanced/commit/e05abf82b2b52d89f9f5c6babec9b63062d8c903))

## [2.2.1](https://github.com/rostools/r-cubed-advanced/compare/2.2.0..2.2.1) - 2025-12-01

### 🐛 Fixes

- *(sessions)* Prevent extra solution code from going into code appendix
  ([fa8cc9f](https://github.com/rostools/r-cubed-advanced/commit/fa8cc9f11185afff55dd9d15b4f524577d6ba926))

- *(sessions)* Forgot to include survey button
  ([072939b](https://github.com/rostools/r-cubed-advanced/commit/072939b0722dd3f03052620d39445de233db59f1))

### ♻️ Refactor

- *(sessions)* Clarify some items in the stats modeling session
  ([720ac42](https://github.com/rostools/r-cubed-advanced/commit/720ac42b433a76634349a67deb86791a4338274b))

### 💄 Styling

- *(sessions)* Have summary items spaced more
  ([8166806](https://github.com/rostools/r-cubed-advanced/commit/816680659a842e417b2285cf0bd091644fb4d78b))

## [2.2.0](https://github.com/rostools/r-cubed-advanced/compare/2.1.2..2.2.0) - 2025-12-01

### ✨ Features

- *(sessions)* Add an optional exercise to end of pipelines output
  ([defe1e6](https://github.com/rostools/r-cubed-advanced/commit/defe1e641a2dadf53a02324646d25d242d2bb34e))

- *(sessions)* Get team to ignore specific files in project work session
  ([7125b9a](https://github.com/rostools/r-cubed-advanced/commit/7125b9a096b7a574eda9bbe208dbd7b6c2fb2d0b))

### 🐛 Fixes

- *(sessions)* Small fixes of pipeline outputs session during review
  ([760a84c](https://github.com/rostools/r-cubed-advanced/commit/760a84ca48f64aee40d61b9adfd69a8646e5b151))

## [2.1.2](https://github.com/rostools/r-cubed-advanced/compare/2.1.1..2.1.2) - 2025-12-01

### 🐛 Fixes

- *(sessions)* Small fixes to dependency during review
  ([b957f05](https://github.com/rostools/r-cubed-advanced/commit/b957f057707ac82a0a4399f37ab025e081df32c7))

- *(sessions)* Small fixes to introduction during review
  ([69e7ea4](https://github.com/rostools/r-cubed-advanced/commit/69e7ea49926ab061fa5113c5d19ae60ea6dd6931))

- *(sessions)* Small stylistic fixes to intro slides during review
  ([e0a0819](https://github.com/rostools/r-cubed-advanced/commit/e0a0819d05760c27931c26f8c362475cbdeda3ad))

- *(sessions)* Small fixes to pipelines setup during review
  ([c9efd08](https://github.com/rostools/r-cubed-advanced/commit/c9efd0844a57c02c13eb955e103369ff4a814c0d))

- *(sessions)* Mermaid chunks need to use `label` to create `Figure #`
  ([8ed84b8](https://github.com/rostools/r-cubed-advanced/commit/8ed84b807b6343420d2f4b5c735657cca6ed4859))

## [2.1.1](https://github.com/rostools/r-cubed-advanced/compare/2.1.0..2.1.1) - 2025-11-30

### 🐛 Fixes

- Small edits to dependency session
  [#307](https://github.com/rostools/r-cubed-advanced/pull/307)
  ([211524e](https://github.com/rostools/r-cubed-advanced/commit/211524e95a69c8f3f17101c57bfd0848b9169f2d))

### 📝 Documentation

- Update CHANGELOG text from template
  ([adf9de4](https://github.com/rostools/r-cubed-advanced/commit/adf9de44bb5994287cbc128e94350d16cc350964))

### 👩‍💻 Miscellaneous

- Update copier template
  ([2769d6d](https://github.com/rostools/r-cubed-advanced/commit/2769d6db6cc54b2909a65104971c983bab548e23))

## [2.1.0](https://github.com/rostools/r-cubed-advanced/compare/2.0.7..2.1.0) - 2025-11-29

### ✨ Features

- *(sessions)* Expand on intro slides to include design thinking
  ([7efa323](https://github.com/rostools/r-cubed-advanced/commit/7efa323abb502625f1fa98af60e497a3c87aa5f1))

### 🐛 Fixes

- *(sessions)* Minor corrections to schedule
  ([5da25ed](https://github.com/rostools/r-cubed-advanced/commit/5da25ed6cf4346a3354199ab61e1fa5caa8f4971))

### ♻️ Refactor

- *(overview)* Small edits to syllabus during review
  ([51d11ae](https://github.com/rostools/r-cubed-advanced/commit/51d11aeb5b6c2d3861eb9595bc4aeef021805478))

- *(sessions)* Add challenges like designing code to landing page
  ([f36383e](https://github.com/rostools/r-cubed-advanced/commit/f36383ee6120493daf6b455c14a72c7533908280))

- *(sessions)* Remove concluding session
  ([0a4fe95](https://github.com/rostools/r-cubed-advanced/commit/0a4fe9555dbbae9cfc15cb40596ff0bd9c46cc01))

### 💄 Styling

- Reformat Markdown
  ([44c1fa0](https://github.com/rostools/r-cubed-advanced/commit/44c1fa0ed4d0c2d60ea3897d85b15bdb3de7afb4))

### 👩‍💻 Miscellaneous

- Remove vscode setting that didn't do anything useful
  ([ca50d40](https://github.com/rostools/r-cubed-advanced/commit/ca50d40b5336451255b9e3e879ea137858a7d4fc))

## [2.0.7](https://github.com/rostools/r-cubed-advanced/compare/2.0.6..2.0.7) - 2025-11-29

### 🐛 Fixes

- *(sessions)* Keybinding is `vis` not `viz`
  ([fee1fa5](https://github.com/rostools/r-cubed-advanced/commit/fee1fa5b34d6434f0189485148c13cec54ea5cf6))

### ♻️ Refactor

- *(sessions)* Update project work to match session changes
  ([fd073d0](https://github.com/rostools/r-cubed-advanced/commit/fd073d056f09ada4b512de4a363248fbe80fafd0))

## [2.0.6](https://github.com/rostools/r-cubed-advanced/compare/2.0.5..2.0.6) - 2025-11-28

### 🐛 Fixes

- *(sessions)* Should be `create_plot_model_results()`
  ([40e3bc2](https://github.com/rostools/r-cubed-advanced/commit/40e3bc21520f89741f899de6d9233e9fd688de12))

- *(sessions)* Append `-new-function` to chunk labels for function scraping
  ([e9a21c9](https://github.com/rostools/r-cubed-advanced/commit/e9a21c9b44dc2bb6e74c471eff213f6457112d39))

- *(sessions)* Should be `keybind.git`
  ([6d1968a](https://github.com/rostools/r-cubed-advanced/commit/6d1968a5be3193459cf4a416d1aa442506e2c495))

### ♻️ Refactor

- *(overview)* Small edits to big picture aims
  ([ab79f27](https://github.com/rostools/r-cubed-advanced/commit/ab79f27af99ac6e30d20d84d55e42af2e37b5c24))

- *(sessions)* Output the model results to `kable()` in Quarto
  ([5848338](https://github.com/rostools/r-cubed-advanced/commit/5848338d8a3d905fbe0f544d521ea162c6aa0785))

- *(sessions)* Split out plotting models into own session
  ([ebcfbba](https://github.com/rostools/r-cubed-advanced/commit/ebcfbba694bfe7c3f0144407c1e86300951c388f))

### 💄 Styling

- Remove empty lines in file
  ([8faff70](https://github.com/rostools/r-cubed-advanced/commit/8faff704698f4ee3962a10585697aff2e16c4ee8))

### 👩‍💻 Miscellaneous

- Remove and ignore `.Rbuildignore`, not needed
  ([2a24456](https://github.com/rostools/r-cubed-advanced/commit/2a24456eb8ab0ec8a81699538bcf27dccff47393))

- Update `packages.bib` file
  ([c596189](https://github.com/rostools/r-cubed-advanced/commit/c596189c544a61daf9e66c79b40b28dc60f8b8cc))

- Add VS Code settings from some guides
  ([90e1aee](https://github.com/rostools/r-cubed-advanced/commit/90e1aee31ae9b9e1b27f40f1d4d25a24886f9f27))

## [2.0.5](https://github.com/rostools/r-cubed-advanced/compare/2.0.4..2.0.5) - 2025-11-26

### 🐛 Fixes

- *(pre-workshop)* `@sec-` got rendered to a list item, fixed
  ([79f0520](https://github.com/rostools/r-cubed-advanced/commit/79f052018c1ae18036b64bb934dff20170f1f0a4))

## [2.0.4](https://github.com/rostools/r-cubed-advanced/compare/2.0.3..2.0.4) - 2025-11-25

### ♻️ Refactor

- *(sessions)* Major update, split stats into three, remove tidymodels
  [#304](https://github.com/rostools/r-cubed-advanced/pull/304)
  ([6733a69](https://github.com/rostools/r-cubed-advanced/commit/6733a697792f324a431c456d6e796b725c6c9c94))

## [2.0.3](https://github.com/rostools/r-cubed-advanced/compare/2.0.2..2.0.3) - 2025-11-24

### 🐛 Fixes

- *(pre-workshop)* Clarify to re-run `gitcreds_set()` again after project
  creation
  ([8ec4af1](https://github.com/rostools/r-cubed-advanced/commit/8ec4af1ffa9a7bdb4c1271caa089a74b526194d4))

## [2.0.2](https://github.com/rostools/r-cubed-advanced/compare/2.0.1..2.0.2) - 2025-11-24

### 🐛 Fixes

- *(pre-workshop)* Comment about Git and RStudio connection
  ([9b43fb8](https://github.com/rostools/r-cubed-advanced/commit/9b43fb805f3a06d113b13bf71913f8c7d815368e))

## [2.0.1](https://github.com/rostools/r-cubed-advanced/compare/2.0.0..2.0.1) - 2025-11-24

### ♻️ Refactor

- *(pre-workshop)* Need to connect to GitHub before installing r3
  ([31f25c1](https://github.com/rostools/r-cubed-advanced/commit/31f25c1157b6e5fe0b7c40b8c1b9d755184e2cb2))

## [2.0.0](https://github.com/rostools/r-cubed-advanced/compare/1.3.4..2.0.0) - 2025-11-21

### ♻️ Refactor

- *(sessions)* **breaking** Major refactor of pipelines session, split into two
  [#301](https://github.com/rostools/r-cubed-advanced/pull/301)
  ([4168a7e](https://github.com/rostools/r-cubed-advanced/commit/4168a7ef82e9c2a70117f3b6fa3a489f4598f7fe))

### 👩‍💻 Miscellaneous

- Ignore auto-created Positron `.vdoc` files
  ([c7357f9](https://github.com/rostools/r-cubed-advanced/commit/c7357f9e13aafcec78c4784317a775a288cbdc59))

## [1.3.4](https://github.com/rostools/r-cubed-advanced/compare/1.3.3..1.3.4) - 2025-11-17

### 🐛 Fixes

- *(pre-workshop)* Correct dependencies for pre-workshop tasks installation
  ([d09bdb4](https://github.com/rostools/r-cubed-advanced/commit/d09bdb40954e63e622a3503c20d5fadb1c50c22d))

## [1.3.3](https://github.com/rostools/r-cubed-advanced/compare/1.3.2..1.3.3) - 2025-11-12

### ♻️ Refactor

- *(pre-workshop)* Clarify about Rtools version to install
  ([6ff6ea9](https://github.com/rostools/r-cubed-advanced/commit/6ff6ea9736176cdd24daf29ba49dbb507a36683b))

## [1.3.2](https://github.com/rostools/r-cubed-advanced/compare/1.3.1..1.3.2) - 2025-11-08

### ♻️ Refactor

- *(sessions)* Focus social activities on more 'emotion'-based questions
  ([9342da1](https://github.com/rostools/r-cubed-advanced/commit/9342da1827ec7cad67b0a9f5607b43f53f5ca994))

### 💄 Styling

- Update rostools Quarto theme
  ([fd35db0](https://github.com/rostools/r-cubed-advanced/commit/fd35db06d3bf4187f992de97cdd9c5e1b9d028b5))

## [1.3.1](https://github.com/rostools/r-cubed-advanced/compare/1.3.0..1.3.1) - 2025-11-04

### ♻️ Refactor

- *(sessions)* Proofreading edits to the intro session
  ([5af5339](https://github.com/rostools/r-cubed-advanced/commit/5af533923088f06dedf8715e42be405ed90dea3e))

- *(sessions)* Note to use `eval: false` so they can take notes in the `qmd`
  ([1c4b627](https://github.com/rostools/r-cubed-advanced/commit/1c4b627ecfd1480c491bf5ee9717d2f9f1ce8f4a))

- *(sessions)* Proofreading review of dependency management
  ([7ae7a24](https://github.com/rostools/r-cubed-advanced/commit/7ae7a24bb2e96392ea33fe669a44addb58331fc4))

### 💄 Styling

- *(sessions)* Use callout blocks rather than footnotes
  ([f5733e6](https://github.com/rostools/r-cubed-advanced/commit/f5733e64d504c4f4dc30050a3b3b42dcdb7e4425))

- *(sessions)* Ran Markdown formatter
  ([05bdfed](https://github.com/rostools/r-cubed-advanced/commit/05bdfed52eb152317d87c50016bbf708f643d795))

## [1.3.0](https://github.com/rostools/r-cubed-advanced/compare/1.2.3..1.3.0) - 2025-11-02

### ✨ Features

- *(pre-workshop)* Expand on comments in download data R script
  ([b0a18ed](https://github.com/rostools/r-cubed-advanced/commit/b0a18edbb1b06e46fe41fc3b2a53ab1612cbb83b))

### 🐛 Fixes

- *(sessions)* Replace `doc/` with `docs/`, from prodigenr change
  ([d6abcf2](https://github.com/rostools/r-cubed-advanced/commit/d6abcf2372bf04689d1703398559943a5bb22eae))

### ♻️ Refactor

- *(pre-workshop)* Greatly simplify Code of Conduct
  ([3356e42](https://github.com/rostools/r-cubed-advanced/commit/3356e42ac3573c4347485c657f6de1d2ceb40bb5))

- *(pre-workshop)* Proofreading edits of pre-workshop tasks
  ([59df9c4](https://github.com/rostools/r-cubed-advanced/commit/59df9c4b5df7b5825ded945db97027672bf8b520))

- *(sessions)* Fix learning objectives of dependencies session
  ([920e5a0](https://github.com/rostools/r-cubed-advanced/commit/920e5a09ef2ea54a0266cdc06d57d2706f79c11a))

- Clarify role of Luke in landing page Acknowledgements
  ([38b6492](https://github.com/rostools/r-cubed-advanced/commit/38b64924020766a158232802d8ce0b9b76a1eb10))

### 💄 Styling

- Add AU logo and fix DDEA logo
  ([4792843](https://github.com/rostools/r-cubed-advanced/commit/47928434c8f3549037e5aa9545714fffecaba325))

### 👩‍💻 Miscellaneous

- Small edit to comment in `.typos.toml`
  ([956e16f](https://github.com/rostools/r-cubed-advanced/commit/956e16ff9cbc1f14aa8f4852b2d5108698d8a62c))

- Trigger auto-linking via downlit
  ([a26517e](https://github.com/rostools/r-cubed-advanced/commit/a26517ee23a455e8c4c72da3b0e37cef5a6f540a))

## [1.2.3](https://github.com/rostools/r-cubed-advanced/compare/1.2.2..1.2.3) - 2025-10-31

### 🐛 Fixes

- *(pre-workshop)* Trigger downlit auto-linking
  ([11b3fc2](https://github.com/rostools/r-cubed-advanced/commit/11b3fc2243aa325ae41f9cbca68bd407f8ce5aab))

### ♻️ Refactor

- *(pre-workshop)* Heavily simplify and shorten the code of conduct
  ([3091979](https://github.com/rostools/r-cubed-advanced/commit/30919792e2f97ff56a4b6cb6427fcf7905abf778))

- *(pre-workshop)* Prodigenr already setups up Git and blank slate
  ([1f104bd](https://github.com/rostools/r-cubed-advanced/commit/1f104bd58372fd6a8414ca42b84547c701344fa8))

- *(pre-workshop)* Small edits of pre-workshop tasks
  ([bf071b4](https://github.com/rostools/r-cubed-advanced/commit/bf071b477626919e93cc746bbfb34483839a39fa))

### 👩‍💻 Miscellaneous

- Setting to use Air in VSCode
  ([102aad8](https://github.com/rostools/r-cubed-advanced/commit/102aad84867f14655321243a7dee5792dd1944db))

- Ignore `quarto_ipynb` files
  ([837fe31](https://github.com/rostools/r-cubed-advanced/commit/837fe319f486d695c4f1be187da2d32a5a7cdc21))

- Update package bib file
  ([c4da145](https://github.com/rostools/r-cubed-advanced/commit/c4da1456c1f4d806790b4f6fefeb89018925aa61))

## [1.2.2](https://github.com/rostools/r-cubed-advanced/compare/1.2.1..1.2.2) - 2025-10-26

### 🐛 Fixes

- *(sessions)* Correct text snippet, needs `_`, not `-`
  ([cd29c63](https://github.com/rostools/r-cubed-advanced/commit/cd29c63d157ba3582db96f83d6851291f2375895))

- Use correct single quote character
  ([5ed237e](https://github.com/rostools/r-cubed-advanced/commit/5ed237e34b4e6b20e22eebfa530ec3b2fecd5e90))

### ♻️ Refactor

- *(appendix)* Don't need this appendix about model variability
  ([f43bb10](https://github.com/rostools/r-cubed-advanced/commit/f43bb10bc9763147c78725a4c663448432df5a30))

- *(appendix)* Teachers note about group assignment isn't needed
  ([2f9a339](https://github.com/rostools/r-cubed-advanced/commit/2f9a33998a97a006ae699e8177c16904a901edd2))

- *(sessions)* Morning review will be structured, rather than recommended
  ([7c6ab41](https://github.com/rostools/r-cubed-advanced/commit/7c6ab412ddcd6640beae9030e848b5851f50f8ac))

- *(sessions)* Use the sticky-up text snippet, not the includes
  ([b0a25ca](https://github.com/rostools/r-cubed-advanced/commit/b0a25ca63d36cf148fa8952cd36123ee6526c20b))

- *(sessions)* Moved objectives into includes file, use in syllabus
  ([d41dacd](https://github.com/rostools/r-cubed-advanced/commit/d41dacd234a50f9d95264015ea1cb78f0f8d84cd))

- *(sessions)* Rename to `dependencies` rather than `smoother-collaboration`
  ([e20ae99](https://github.com/rostools/r-cubed-advanced/commit/e20ae993ed5b3a2c40cf58b4313753556da0661d))

- *(sessions)* Rename session to "Dependency management"
  ([a83e45c](https://github.com/rostools/r-cubed-advanced/commit/a83e45c559d6045ccc73b5bcb03da33544aedec7))

- *(sessions)* Move collaboration discussion to the introduction
  ([4e70860](https://github.com/rostools/r-cubed-advanced/commit/4e70860b28d7e27f12d4b839af928cdfc26b0848))

- Move styler text into pre-workshop tasks
  ([c2a0d36](https://github.com/rostools/r-cubed-advanced/commit/c2a0d362b0ce44b9d7eaac678fb01506bdb2ba99))

### 📝 Documentation

- Switch to using `stable` lifecycle badge
  ([d2bdb9e](https://github.com/rostools/r-cubed-advanced/commit/d2bdb9ed3e11cdb5efe0a0cccfc4aad47f34853a))

- Rebuilt README
  ([d44ae48](https://github.com/rostools/r-cubed-advanced/commit/d44ae48b28eb2182922086c1ea244af4b8b6d6bf))

### 💄 Styling

- Prevent numbering in appendix files
  ([7b95937](https://github.com/rostools/r-cubed-advanced/commit/7b95937661a4b83cc42c0284721cabdc64a29267))

### 👩‍💻 Miscellaneous

- These includes have been moved into theme
  ([b6b0a91](https://github.com/rostools/r-cubed-advanced/commit/b6b0a9131e3c707d579eec34975146c547c0b59f))

- Simplify the justfile a bit, plus split precommit runs into two recipes
  ([ceedb96](https://github.com/rostools/r-cubed-advanced/commit/ceedb96ea3cce2a81a2fc4ba8e1ba51d5e405a1f))

- Fix license text on sidebar
  ([3b81034](https://github.com/rostools/r-cubed-advanced/commit/3b81034e18e8184c81f783654eee3c363cedcc9e))

## [1.2.1](https://github.com/rostools/r-cubed-advanced/compare/1.2.0..1.2.1) - 2025-10-26

### ♻️ Refactor

- *(sessions)* Revise to using Quarto snippets rather than includes
  ([72dab9f](https://github.com/rostools/r-cubed-advanced/commit/72dab9f2837fb836acfae83bdabb95999c5b9e5d))

- *(sessions)* Convert reading sections into standalone sections
  ([915b768](https://github.com/rostools/r-cubed-advanced/commit/915b76813a291f3f9417d3e9e7b5eb09ba15b184))

- *(sessions)* Move learning objectives into includes files
  ([fd8c9f4](https://github.com/rostools/r-cubed-advanced/commit/fd8c9f46da6f25f9626ca3af2adbf03a8d0f7b7c))

- *(sessions)* No longer need start of workshop tasks
  ([2bf1327](https://github.com/rostools/r-cubed-advanced/commit/2bf132714f056e02de1842024f7e2c39c9fbc89a))

- *(sessions)* Match discussion activities format from other workshops
  ([1622f2a](https://github.com/rostools/r-cubed-advanced/commit/1622f2aa4d0c8f75a67557ebcb6681a029a9fdaf))

- *(sessions)* Match exercise section's format with other workshops
  ([9ba88b7](https://github.com/rostools/r-cubed-advanced/commit/9ba88b7fc621196857b128c1217b15e853b13872))

### 📝 Documentation

- Add DOI information from Zenodo
  ([043d2a5](https://github.com/rostools/r-cubed-advanced/commit/043d2a52ccc431d1b19f5a2d4f00d6d1177c7387))

### 👩‍💻 Miscellaneous

- Ignore the mispelling
  ([b3f6354](https://github.com/rostools/r-cubed-advanced/commit/b3f6354a3afd81a6ab7acdb9df3fa4d8e9e5fbee))

## [1.2.0](https://github.com/rostools/r-cubed-advanced/compare/1.1.0..1.2.0) - 2025-09-06

### ✨ Features

- *(pre-workshop)* Put workshop Code of Conduct into repo from guides
  ([d8bdeb8](https://github.com/rostools/r-cubed-advanced/commit/d8bdeb8f78e8cfd3d1d99ece4c180a2078983933))

### 🐛 Fixes

- *(overview)* `analyses` for link, not `analysis`
  ([1540630](https://github.com/rostools/r-cubed-advanced/commit/15406305c19a90660f5e0c36eac39f95b7bb1f64))

- *(pre-workshop)* Wrong link to pre-workshop tasks
  ([faa2724](https://github.com/rostools/r-cubed-advanced/commit/faa2724a68e6839c516f97fa5eedf5cc011b9ead))

- *(sessions)* Use `rostools-theme` for revealjs slides
  ([bb06715](https://github.com/rostools/r-cubed-advanced/commit/bb0671567f728ed2c5a94c97cdf2f4397a8860b2))

- *(sessions)* Don't need explicit `label`, it's duplicate in chunk label
  ([fc9c635](https://github.com/rostools/r-cubed-advanced/commit/fc9c635879e4183f7ba2b9dc590484145d9c76f8))

- Replace to normal single quote
  ([8bbe595](https://github.com/rostools/r-cubed-advanced/commit/8bbe595b0eac2a95eab9f921a31723892c264400))

- Correct link to `_contributors.yml`
  ([4b92a1d](https://github.com/rostools/r-cubed-advanced/commit/4b92a1de4e9f2c1c794f378897ccbfa2cc5fd7cf))

- Use `rostools-theme` extension name, not `r3`
  ([401f915](https://github.com/rostools/r-cubed-advanced/commit/401f9156e0ebeaf3548822e7d3c60683a4b6fd5f))

- Should be spelled `internal`, not `interntal`
  ([76daf21](https://github.com/rostools/r-cubed-advanced/commit/76daf2155c8517688458c29a6e856809d00b453a))

### ♻️ Refactor

- *(overview)* Replace survey link with shortcode to link
  ([623b7aa](https://github.com/rostools/r-cubed-advanced/commit/623b7aa4af0d9260a503e2eec2fcbc8b79b51069))

- *(overview)* Split 'is this for you' into own file
  ([a3bdee1](https://github.com/rostools/r-cubed-advanced/commit/a3bdee197938d4f5bc4efcc0f224fddb8cb0039a))

- *(overview)* List sessions in syllabus
  ([ab59c17](https://github.com/rostools/r-cubed-advanced/commit/ab59c17b3cda244c2674ce3bb21f3d8893c1566c))

- *(overview)* Simplify learning design, from template
  ([2176264](https://github.com/rostools/r-cubed-advanced/commit/217626494570dcba07353337c7a8ee0d7f8db16e))

- *(pre-workshop)* Split installing programs into own files
  ([ef6604b](https://github.com/rostools/r-cubed-advanced/commit/ef6604b5488710b0f3e5654886479e91851697b3))

- *(pre-workshop)* Split "setup git" into own page
  ([e0aae15](https://github.com/rostools/r-cubed-advanced/commit/e0aae1505e4d4083c28b3c96abb6d0e9e8bc3c87))

- *(pre-workshop)* Split 'create project' into own page
  ([2ccf5d0](https://github.com/rostools/r-cubed-advanced/commit/2ccf5d05f369fdc642352b60f9bec3d43c25a74a))

- *(pre-workshop)* Split out 'download data' tasks into own page
  ([b5c5495](https://github.com/rostools/r-cubed-advanced/commit/b5c5495c44fa8cebe14fce7f62e172ad4457da61))

- *(pre-workshop)* Split out 'pre-reading' tasks into own page
  ([186bf5f](https://github.com/rostools/r-cubed-advanced/commit/186bf5fa00e6100c3aa455fc369b9c1b43d59f15))

- *(pre-workshop)* Revise last task, mostly reformatting
  ([3b13658](https://github.com/rostools/r-cubed-advanced/commit/3b1365827937ade4843bcf8ce313ac9193b8060f))

- *(pre-workshop)* Don't need R code chunks in pre-workshop overview
  ([66877fc](https://github.com/rostools/r-cubed-advanced/commit/66877fcbbc99194f32d479566d30d2aa22fe81cc))

- *(pre-workshop)* Edits and corrections to tasks in overview
  ([31e5032](https://github.com/rostools/r-cubed-advanced/commit/31e503245de070d7fb9d96189e3d00b67d8e46ea))

- *(pre-workshop)* Rename file to `overview.qmd` in tasks
  ([1ec31fb](https://github.com/rostools/r-cubed-advanced/commit/1ec31fbab1260255608bcb2f57a5f25f06b41b96))

- *(pre-workshop)* Simplify code of conduct, from template
  ([90f2b73](https://github.com/rostools/r-cubed-advanced/commit/90f2b73f5a186835eaca29dee3b31aa24a3fa8cd))

- *(pre-workshop)* Don't eval the pre-workshop docs
  ([9593ffa](https://github.com/rostools/r-cubed-advanced/commit/9593ffa9d15e2ee510e16e31917a6c0fbc64581e))

- Minor fixes after update from template
  ([c9f1b3d](https://github.com/rostools/r-cubed-advanced/commit/c9f1b3d2042b5a3548e829f91363da6ed70a56a0))

### 📝 Documentation

- Expand on the README, via the template changes
  ([9d1dcd9](https://github.com/rostools/r-cubed-advanced/commit/9d1dcd966c6b1ae14a3dbef640985370382e65ea))

- Generated the `_contributors.qmd` file
  ([f4ed255](https://github.com/rostools/r-cubed-advanced/commit/f4ed2559c65e18073c2176cea898a83be42cae36))

- Updates to contributing from template
  ([a82531e](https://github.com/rostools/r-cubed-advanced/commit/a82531edbb56d229845e7bedd5442ec9862d37f3))

- Update README from template
  ([148de5f](https://github.com/rostools/r-cubed-advanced/commit/148de5fcf36cb7f5c6e3639c4547795f0dd1045e))

### 💄 Styling

- Ran R formatter
  ([d60784c](https://github.com/rostools/r-cubed-advanced/commit/d60784cc1417fb98203be1962a0c9a2294c2c94f))

### 👩‍💻 Miscellaneous

- Add `.zenodo.json` file for metadata upload to Zenodo
  ([42f50ad](https://github.com/rostools/r-cubed-advanced/commit/42f50ad429be85e95285150bbca9e250f81a5f9b))

- Add `_metadata.yml` for cross-website common items
  ([d49f3f1](https://github.com/rostools/r-cubed-advanced/commit/d49f3f10f2afd2a893c912319fb0ab9290d669eb))

- Use 4.4.0 for R, to match minimum for learners
  ([e6a734b](https://github.com/rostools/r-cubed-advanced/commit/e6a734b8cbecc997af0597b4b10ca0afb75876c0))

- Include all pre-workshop task pages in sidebar
  ([af9d5a2](https://github.com/rostools/r-cubed-advanced/commit/af9d5a2981bfbd34062b5537a8d371aa57c9729e))

- Connect brand to `_quarto.yml`
  ([2667052](https://github.com/rostools/r-cubed-advanced/commit/266705201cd6e42e647e8c80f1c1bccd696f9846))

- Add empty conclusion files to fill in later
  ([3d3b0e2](https://github.com/rostools/r-cubed-advanced/commit/3d3b0e2cbf19b5ed785657c199f72fffa4616d1f))

- Contributors outputs to text, but redirects to file in justfile
  ([cd937fb](https://github.com/rostools/r-cubed-advanced/commit/cd937fba5b3dece6e293193939f6691c92a9376f))

- Update precommit hook versions
  ([d8bcb39](https://github.com/rostools/r-cubed-advanced/commit/d8bcb39e14c97ff68c34c23d97d68fb2fa516b45))

- Remove trailing `/` from URLs
  ([0af77f6](https://github.com/rostools/r-cubed-advanced/commit/0af77f6db693cfc8adf6e160b6f343556aed1a22))

- Update template version
  ([57ed335](https://github.com/rostools/r-cubed-advanced/commit/57ed335ba732892b4b7d4a1dcd3431926da534f1))

- Switch value to `isIdenticalTo` for Zenodo
  ([f9fe63d](https://github.com/rostools/r-cubed-advanced/commit/f9fe63dd7c0c533536d93978d0b6760d22507149))

- Exclude irrelevant files/folders when listing todos
  ([f303a35](https://github.com/rostools/r-cubed-advanced/commit/f303a35e2eac1afe3cab53c0ed80c405770a52e1))

- Match with recipe name, use `update` for quarto
  ([d36217b](https://github.com/rostools/r-cubed-advanced/commit/d36217b44ab2aff74788fe2f1aba19f01fdaafb5))

- Add `revert` as branch type in vscode settings
  ([c74d91e](https://github.com/rostools/r-cubed-advanced/commit/c74d91e7765b23b08890bbb0cc71d325df95e51a))

- Formatted site-counter file
  ([9513ebc](https://github.com/rostools/r-cubed-advanced/commit/9513ebc39fa387f56648409854f9e70ed8c67bba))

- Regenerated `packages.bib` file
  ([2cfd061](https://github.com/rostools/r-cubed-advanced/commit/2cfd06116b449f176dbe194e1e93d9b89dfc80a8))

### ⏪ Revert

- *(pre-workshop)* Bring back full 'connect to GitHub' text
  ([91198f6](https://github.com/rostools/r-cubed-advanced/commit/91198f68013f5b2082a72a6510cba62aa6fffc41))

## [1.1.0](https://github.com/rostools/r-cubed-advanced/compare/v2024.12.10..1.1.0) - 2025-08-28

### ✨ Features

- *(overview)* Add learning design page to overview
  ([035708d](https://github.com/rostools/r-cubed-advanced/commit/035708d50bab4dbc383d50ea6ee8df09af9024a0))

- Add `star-us` includes block
  ([96e6526](https://github.com/rostools/r-cubed-advanced/commit/96e652608589703edd51064292a23611319bda67))

- Add a section specifically for teachers to appendix
  ([69e0b60](https://github.com/rostools/r-cubed-advanced/commit/69e0b60324ec73d644c188ed51444962e748cf32))

- Add suvery button includes
  ([cdef349](https://github.com/rostools/r-cubed-advanced/commit/cdef3496d95066a2bf19766098590f5df8e55dc9))

- Have own page for pre-workshop survey
  ([9b2815a](https://github.com/rostools/r-cubed-advanced/commit/9b2815a9a4ed6b1d6e0307a42af09cf6d5cde0a7))

- Add badges to landing page
  ([99516b4](https://github.com/rostools/r-cubed-advanced/commit/99516b43db5aa5df6775199ed995b3fd1444df17))

### 🐛 Fixes

- These were moved out of samwise
  ([5bc1fb3](https://github.com/rostools/r-cubed-advanced/commit/5bc1fb39f30b75a58fa4b45aff982b7d3dc8ac36))

### ♻️ Refactor

- *(overview)* Simplified text in schedule
  ([7852877](https://github.com/rostools/r-cubed-advanced/commit/785287762aaef47517fcd2bf1f60ed27b0bed4c3))

- Rename "course" to "workshop"
  ([2f5f46f](https://github.com/rostools/r-cubed-advanced/commit/2f5f46f9d3c7493347ed4376ce8ae109a76cd2ad))

- Small edits to syllabus file
  ([234c3f3](https://github.com/rostools/r-cubed-advanced/commit/234c3f3ff4ea3bb7040277c3e2d0d399b345c9b4))

- Switch to full Markdown version of CC-BY
  ([74ccc09](https://github.com/rostools/r-cubed-advanced/commit/74ccc092dafefdb4cd834868f55b70ca1df71727))

- Fill out CONTRIBUTING with more details
  ([7d53e4c](https://github.com/rostools/r-cubed-advanced/commit/7d53e4cb249fe221aef569ddf3021b8ff969746b))

- Improve landing page, with changes from template
  ([929efd5](https://github.com/rostools/r-cubed-advanced/commit/929efd59411218e8da38e99c598df9dcc8f354b8))

- Update `_quarto.yml` to match template changes
  ([55f8496](https://github.com/rostools/r-cubed-advanced/commit/55f849636543235bfa0b6423ff4090b7e4401711))

- Split reading website into includes
  ([cd5f78a](https://github.com/rostools/r-cubed-advanced/commit/cd5f78a98a4dbda84b8aac150b934b6168bd71cd))

### 💄 Styling

- Reformat Markdown
  ([bbd156d](https://github.com/rostools/r-cubed-advanced/commit/bbd156d8b1b5360ed2569a07d9a01f92e017c1bb))

- Update rostools theme extension
  ([b0226ba](https://github.com/rostools/r-cubed-advanced/commit/b0226ba59f131e2da74f96ba005f426638e98a51))

### 👷 CI/CD

- Improve security of CI workflows (via template updates)
  ([5e72fec](https://github.com/rostools/r-cubed-advanced/commit/5e72fec003015419783a20f7d6568428ba9df199))

- Add Dependabot workflow
  ([557ebe1](https://github.com/rostools/r-cubed-advanced/commit/557ebe172aef08629dedaf2ef4f1e9eac9f3f060))

### 👩‍💻 Miscellaneous

- *(sync)* Synced local '.github/workflows/' with remote '.github/workflows/'
  ([69da66a](https://github.com/rostools/r-cubed-advanced/commit/69da66ae51915c437adc4ab246df33eae8ae9a01))

- *(sync)* Synced local '.gitignore' with remote '.gitignore'
  ([3e46bc4](https://github.com/rostools/r-cubed-advanced/commit/3e46bc4844f54b819212afccb7eda2f5ba651923))

- *(sync)* Synced local '.github/workflows/add-to-project.yml' with remote
  '.github/workflows/common/add-to-project.yml'
  ([b75b691](https://github.com/rostools/r-cubed-advanced/commit/b75b69162f1af29b05c9c4652a23829c1f990c95))

- *(sync)* Synced local '.github/workflows/build-website.yml' with remote
  '.github/workflows/common/build-website-r.yml'
  ([0f2c51c](https://github.com/rostools/r-cubed-advanced/commit/0f2c51ce1defa2e4abbb61c6b40e44823d5cd949))

- *(sync)* Synced local 'justfile' with remote '\_common/justfile-r'
  ([f4d0946](https://github.com/rostools/r-cubed-advanced/commit/f4d094614a628378bd1076223dccbca1e1dddb14))

- *(sync)* Synced local '\_extensions/rostools/r3-theme/' with remote
  '\_extensions/r3-theme/'
  ([1cc4f28](https://github.com/rostools/r-cubed-advanced/commit/1cc4f282f87e9ff8d27c972d12dcb039507eb589))

- *(sync)* Synced local '.vscode/' with remote '.vscode/'
  ([394e805](https://github.com/rostools/r-cubed-advanced/commit/394e80506f65a8bca50d587e5c2f12bc80e3d2b3))

- *(sync)* Synced local '\_extensions/rostools/r3-theme/' with remote
  '\_extensions/r3-theme/'
  ([27ba858](https://github.com/rostools/r-cubed-advanced/commit/27ba8583c913e9e32b88e951208684cea6bc5b34))

- *(sync)* Synced local '\_extensions/rostools/r3-theme/' with remote
  '\_extensions/r3-theme/'
  ([a5a8e28](https://github.com/rostools/r-cubed-advanced/commit/a5a8e28e6a9d3d84ac60704090cc36319137694c))

- *(sync)* Synced local '.vscode/' with remote '.vscode/'
  ([7c173b3](https://github.com/rostools/r-cubed-advanced/commit/7c173b3f0badbcc856a92e0dac138ccd781a4515))

- *(sync)* Synced local '\_extensions/rostools/r3-theme/' with remote
  '\_extensions/r3-theme/'
  ([a75e84b](https://github.com/rostools/r-cubed-advanced/commit/a75e84b60693ec145b8b149b6d3b903292842ebd))

- *(sync)* Synced local '.vscode/' with remote '.vscode/'
  ([baa6291](https://github.com/rostools/r-cubed-advanced/commit/baa629128d5f3f252bebc0baa2c6c1622e1ff16a))

- *(sync)* Synced local '.github/workflows/build-website.yml' with remote
  '.github/workflows/common/build-website-r.yml'
  ([45888eb](https://github.com/rostools/r-cubed-advanced/commit/45888ebfdbf5a25a27aee816686f125c9d2ee709))

- *(sync)* Synced local '.vscode/' with remote '.vscode/'
  ([3918aba](https://github.com/rostools/r-cubed-advanced/commit/3918aba0fc80ad2c9dbc1f17c65dda4fff462a88))

- *(sync)* Synced local '.gitignore' with remote '.gitignore'
  ([540ea3a](https://github.com/rostools/r-cubed-advanced/commit/540ea3ad7e4ddc0dc0895a5ee0989b1434ae2b80))

- *(sync)* Synced local 'justfile' with remote '\_common/justfile-r'
  ([981e3b6](https://github.com/rostools/r-cubed-advanced/commit/981e3b618684fe23010b77ef1be2a38df1ff0d8f))

- *(sync)* Synced local '\_extensions/rostools/r3-theme/' with remote
  '\_extensions/r3-theme/'
  ([1fb945b](https://github.com/rostools/r-cubed-advanced/commit/1fb945b032f4c05f4127caac036ac2bc6ab08a2e))

- *(sync)* Synced local '.vscode/' with remote '.vscode/'
  ([d70922b](https://github.com/rostools/r-cubed-advanced/commit/d70922bf1b2ac7f4b77e732b502a135d147aba42))

- *(sync)* Synced local '.gitignore' with remote '.gitignore'
  ([a8841b5](https://github.com/rostools/r-cubed-advanced/commit/a8841b5a74f9a70e0f5689c5e61ca951d55db371))

- *(sync)* Synced local '\_extensions/rostools/r3-theme/' with remote
  '\_extensions/r3-theme/'
  ([5ae29d8](https://github.com/rostools/r-cubed-advanced/commit/5ae29d89c583560f1a7856a4bb7450f94a7db1af))

- *(sync)* Synced local '\_extensions/rostools/r3-theme/' with remote
  '\_extensions/r3-theme/'
  ([03c29d2](https://github.com/rostools/r-cubed-advanced/commit/03c29d23afecf7eeee2c5af33834087742a2ce50))

- *(sync)* Synced local '.vscode/' with remote '.vscode/'
  ([4592475](https://github.com/rostools/r-cubed-advanced/commit/4592475ff1e39ad30bed7777cbdbbe8cc6a0212f))

- *(sync)* Synced local '.gitignore' with remote '.gitignore'
  ([ffd16ee](https://github.com/rostools/r-cubed-advanced/commit/ffd16ee52d1be8f6b0c9011e2ad2795c77e6545b))

- *(sync)* Created local '.pre-commit-config.yaml' from remote
  '.pre-commit-config.yaml'
  ([24281c5](https://github.com/rostools/r-cubed-advanced/commit/24281c5d4661cb3eb2ffaaa6faf09031cbb9998d))

- *(sync)* Synced local '.github/workflows/build-website.yml' with remote
  '.github/workflows/common/build-website-r.yml'
  ([827f36f](https://github.com/rostools/r-cubed-advanced/commit/827f36fc321c385499b078a551745d413cedc0b8))

- *(sync)* Synced local 'justfile' with remote '\_common/justfile-r'
  ([348c4ce](https://github.com/rostools/r-cubed-advanced/commit/348c4ce89d54c0143a446d51dd023073fb2c7a7b))

- *(sync)* Created local '.air.toml' from remote '\_common/.air.toml'
  ([8168805](https://github.com/rostools/r-cubed-advanced/commit/8168805b3ea628ef49507e02aa9a15b3450c8c33))

- Update material version
  ([ebd1b2c](https://github.com/rostools/r-cubed-advanced/commit/ebd1b2c1f5edafb2504bc16ee176964226106744))

- Split into `overview` and `pre-workshop`
  ([db4f024](https://github.com/rostools/r-cubed-advanced/commit/db4f0249161db41bf57d9a35f9212c12b73b4a34))

- Update rostools Quarto theme
  ([4c9b08c](https://github.com/rostools/r-cubed-advanced/commit/4c9b08c2fb17c87667bfa8c9dcf92208b12443c3))

- This is now in the extension
  ([a6825d3](https://github.com/rostools/r-cubed-advanced/commit/a6825d3cf7b5911e7eedf55336b4a91f06122160))

- Dependency package was renamed to "samwise"
  ([902388b](https://github.com/rostools/r-cubed-advanced/commit/902388bb32509c98d0c6364e68b4d98d0d4244ac))

- Make new sections to match changes in github-intro
  ([6452050](https://github.com/rostools/r-cubed-advanced/commit/64520507a1e3c46b12c09548a9cda9ccd5e3209e))

- Add additional pre-commit hooks and bumped versions
  ([24e28d7](https://github.com/rostools/r-cubed-advanced/commit/24e28d7739d6415bfdb8c071ca7dba0bbf21543b))

- Add auto-release workflow
  ([4e45121](https://github.com/rostools/r-cubed-advanced/commit/4e4512154a0734e4aaffa2441b091642013aca12))

- Update justfile based on `template-workshop`
  ([4704818](https://github.com/rostools/r-cubed-advanced/commit/47048180dfca14ac80a9a19971f093c11c822c3a))

- Add CODEOWNERS
  ([9aae7eb](https://github.com/rostools/r-cubed-advanced/commit/9aae7ebe6b70ede3f181a78f4b04ae143b21afa7))

- Add EditorConfig
  ([0ff5432](https://github.com/rostools/r-cubed-advanced/commit/0ff5432d9347e22c838f9cf78ee5f4fc67614811))

- Add typos config file
  ([2ee27c1](https://github.com/rostools/r-cubed-advanced/commit/2ee27c1501d82ab0af64d83fecd882684562cff7))

- Add Air R formatter config file
  ([2dde8b4](https://github.com/rostools/r-cubed-advanced/commit/2dde8b4be0241f979dbdcf033658fbf89e82878d))

- Minor updates to vscode settings
  ([846ee62](https://github.com/rostools/r-cubed-advanced/commit/846ee626e012405dc693a17718dda969ee2b911d))

- Add pull request template
  ([b0ba8d1](https://github.com/rostools/r-cubed-advanced/commit/b0ba8d1264f956ba61e367a113074beae1712cb3))

- Add script to generate list of contributors
  ([0d24e0f](https://github.com/rostools/r-cubed-advanced/commit/0d24e0f9f63bdbd9981b105ac6129c415e120055))

- Don't need to ignore html files
  ([fc35ad9](https://github.com/rostools/r-cubed-advanced/commit/fc35ad97db3679cdc8ad15d028d99221c427d4aa))

- Start the versioning at 1.0.0
  ([499e367](https://github.com/rostools/r-cubed-advanced/commit/499e367e9d5d9cfe33ba406dca4d537284fa9490))

- Add copier answer file after using template
  ([fcafd21](https://github.com/rostools/r-cubed-advanced/commit/fcafd21319cfe0fc65178bfc4bd7da1898913270))

- Set `AlwaysSaveHistory` to no
  ([2f5c5f9](https://github.com/rostools/r-cubed-advanced/commit/2f5c5f9eb4165e4ae8e23903ebf3432a43db160f))

- Pin a higher version of R (4.1.0)
  ([4a9d620](https://github.com/rostools/r-cubed-advanced/commit/4a9d620322d4597c449d5670fc80dd9543742927))

## [2024.12.10](https://github.com/rostools/r-cubed-advanced/compare/v2023.11.08..v2024.12.10) - 2024-12-12

### ✨ Features

- Add a "code used" section to the sessions
  ([ffb3194](https://github.com/rostools/r-cubed-advanced/commit/ffb31944a030907164c44d8fce4ab125f9445e69))

### 🐛 Fixes

- *(preamble)* Downlit didn't seem to work, but this seems to fix it
  ([e5739b1](https://github.com/rostools/r-cubed-advanced/commit/e5739b1e3ceb5b602b45f64e494a11c42db7cb3f))

- *(preamble)* Can't have section refs start with `-`
  ([a96cbdc](https://github.com/rostools/r-cubed-advanced/commit/a96cbdc42b9b380639d0d2f3bed09f7c35fd6b2e))

- *(sessions)* The output is a message, so need to set message to true
  ([7c1ac47](https://github.com/rostools/r-cubed-advanced/commit/7c1ac472f20b6026bb05e7e15f97601817580f8e))

- *(sessions)* Should be "up" not "notes"
  ([60105f2](https://github.com/rostools/r-cubed-advanced/commit/60105f2f8d955a2447462950cde94a3e1f968c57))

- Clarify that the exercise has two parts!
  ([75ab711](https://github.com/rostools/r-cubed-advanced/commit/75ab711915bdd01262c269943dffb4450e77e1b4))

- Mermaid arrows had disappeared, fixed it
  ([5670a6a](https://github.com/rostools/r-cubed-advanced/commit/5670a6a5338c79152e67532825b697c1401cd060))

- The logos weren't rendering properly
  ([8b55569](https://github.com/rostools/r-cubed-advanced/commit/8b55569de54bc43d9adec10dcfd64fed810a7b28))

- References weren't printing, this fixes that
  ([480fafa](https://github.com/rostools/r-cubed-advanced/commit/480fafa7ac142761f0249f502daaa09c1436498b))

- The code appendix wasn't working correctly, needed to use clearer regex
  ([7ded470](https://github.com/rostools/r-cubed-advanced/commit/7ded470b0a332e722db3c7344413d99c75ef432a))

### ♻️ Refactor

- *(sessions)* Split out instructor review note into includes doc
  ([69e127a](https://github.com/rostools/r-cubed-advanced/commit/69e127ad640dd9df7247771aaf964fc059154112))

- Moved some old code from r3admin into functions
  ([c96beff](https://github.com/rostools/r-cubed-advanced/commit/c96beff1436fe0d3300655093115ad84ddc13312))

- Use base pipe instead
  ([67510d0](https://github.com/rostools/r-cubed-advanced/commit/67510d0ee1d95d2cea71417b1a667095014d8177))

- This shouldn't be called `functions.R` [skip ci]
  ([a80d802](https://github.com/rostools/r-cubed-advanced/commit/a80d8020b65ebbfd08fba58d894e00964956eeca))

### 📝 Documentation

- *(appendix)* Move extra exercise to where it would be done, but collapsed
  ([6527010](https://github.com/rostools/r-cubed-advanced/commit/652701090b1b3ba16ffcf1ae1410dac67c9d58c0))

- *(preamble)* Move auto-save section into precourse tasks
  [#187](https://github.com/rostools/r-cubed-advanced/pull/187)
  ([1984d4b](https://github.com/rostools/r-cubed-advanced/commit/1984d4b4469f0b4087f531e6fa7ed97d97ad085d))

- *(preamble)* Move GitHub connection section to precourse tasks
  [#188](https://github.com/rostools/r-cubed-advanced/pull/188)
  ([ff992cc](https://github.com/rostools/r-cubed-advanced/commit/ff992cc5d011d3a9415fdc614d71591983a148f0))

- *(preamble)* Small visual fix to not assign read output
  ([26fb5ee](https://github.com/rostools/r-cubed-advanced/commit/26fb5eeaa586aeab176e141ccade7511ad7c33e5))

- *(preamble)* Increase version numbers output from r3
  ([996b5d8](https://github.com/rostools/r-cubed-advanced/commit/996b5d845ebf7b499a78a7c51d1ea322515aeb04))

- *(preamble)* Include some pre-reading tasks in pre-course
  ([66833ea](https://github.com/rostools/r-cubed-advanced/commit/66833eae70edd8f05b5efccefd62ae2f5d1c3a75))

- *(preamble)* Small typo and formatting fixes
  ([2f5c093](https://github.com/rostools/r-cubed-advanced/commit/2f5c093b8ac07b54f77583fed798beb333f03fcf))

- *(preamble)* Clarify Git and GitHub tasks sections
  [#219](https://github.com/rostools/r-cubed-advanced/pull/219)
  ([7c465fd](https://github.com/rostools/r-cubed-advanced/commit/7c465fd9b921534f255d50694262a5113bd13419))

- *(sessions)* Don't need this anymore, since it's been fixed in prodigenr
  [#189](https://github.com/rostools/r-cubed-advanced/pull/189)
  ([bcfe318](https://github.com/rostools/r-cubed-advanced/commit/bcfe318cfc2e3406a8239f7aa35e2316548edc0d))

- *(sessions)* Remove section on using YAML for canonical mode
  [#190](https://github.com/rostools/r-cubed-advanced/pull/190)
  ([ffdecf9](https://github.com/rostools/r-cubed-advanced/commit/ffdecf9296a50a9dc1131eab00a1deafcc912e0e))

- *(sessions)* Show how to include this function into previous code
  ([3f72a09](https://github.com/rostools/r-cubed-advanced/commit/3f72a09c155702b14480353bf77396e1641eba96))

- *(sessions)* Include an instructors note before section
  ([d03f9c8](https://github.com/rostools/r-cubed-advanced/commit/d03f9c8aff9a70030f5a59010dca00131fe146a8))

- *(sessions)* Add targets to setup chunk for downlit linking
  ([00c2f68](https://github.com/rostools/r-cubed-advanced/commit/00c2f6842f2b503f964fa2af972ace8c874b0f47))

- *(sessions)* Add project work page to course
  [#203](https://github.com/rostools/r-cubed-advanced/pull/203)
  ([1477d6d](https://github.com/rostools/r-cubed-advanced/commit/1477d6d1835599efcba9913c1498df766015d1e4))

- *(sessions)* Reinforce to *not* interpret results
  ([cdd6fbb](https://github.com/rostools/r-cubed-advanced/commit/cdd6fbb3dc31c04ad6db48cd50fe257c9120cc0e))

- *(sessions)* Add explanation about the store
  ([6b994c2](https://github.com/rostools/r-cubed-advanced/commit/6b994c296b5dc2e3cb663710b49c01114732aa42))

- *(sessions)* Need to include the `Title` in the description for things to work
  [#223](https://github.com/rostools/r-cubed-advanced/pull/223)
  ([6634287](https://github.com/rostools/r-cubed-advanced/commit/663428799bb6e4da8d0bcfda866723f27aafd4cd))

- *(sessions)* Split exercises up into smaller sets
  ([f5ff5cf](https://github.com/rostools/r-cubed-advanced/commit/f5ff5cfdf5d56613edba31e8e03a6bda0662a647))

- *(sessions)* Include a callout block about keeping notes
  ([7202982](https://github.com/rostools/r-cubed-advanced/commit/7202982d39a1c41fed07c662dc9ff3f11ccc8762))

- *(sessions)* Have project structures be side by side
  ([171117e](https://github.com/rostools/r-cubed-advanced/commit/171117ea9f9a0e703f62fc62ce79b2b6415116c6))

- *(sessions)* Add small fix to delete the report file
  ([1993121](https://github.com/rostools/r-cubed-advanced/commit/1993121aede3c7d5156d46ff76f6eeae8ed52a97))

- *(sessions)* Small clarification to not write the code shown
  ([09ff3df](https://github.com/rostools/r-cubed-advanced/commit/09ff3dfa18ed4ea457f723b50cd093384fd1e44f))

- *(sessions)* Small formatting fix
  ([8f16635](https://github.com/rostools/r-cubed-advanced/commit/8f16635d205d63b7ef96adbb3c170aeba4630d28))

- *(sessions)* Revise and simplify stats text
  [#233](https://github.com/rostools/r-cubed-advanced/pull/233)
  ([bc5dd80](https://github.com/rostools/r-cubed-advanced/commit/bc5dd800de7c82f4bfa93fecdfb519fef4a45703))

- *(sessions)* Small formatting fixes
  ([0d0f8aa](https://github.com/rostools/r-cubed-advanced/commit/0d0f8aa90f8fc1a93eb0ce89436bf9852e610cc1))

- *(sessions)* Define T1D abbreviation
  ([d48adf1](https://github.com/rostools/r-cubed-advanced/commit/d48adf1b0cc3ba1f1389d23e132150663c3f2d35))

- *(sessions)* Forgot a space here
  ([3e5b0ff](https://github.com/rostools/r-cubed-advanced/commit/3e5b0ff8e2c05e1a8f2e4d0254bfc9e1f628e70e))

- *(sessions)* Add sticky notes to reading tasks in basic stats session
  ([f56dfe7](https://github.com/rostools/r-cubed-advanced/commit/f56dfe7981201b689dd8300c52f929b60b353ae0))

- *(sessions)* Forgot to include sticky notes for this reading task
  ([6587437](https://github.com/rostools/r-cubed-advanced/commit/65874372dca96ae6f2e9213af2bd66f1647d670f))

- *(sessions)* We have been using outcome as the term for y
  ([068f4ea](https://github.com/rostools/r-cubed-advanced/commit/068f4ea0d5db7bc60017477f172cf41a15dbf403))

- *(sessions)* Add space between words
  ([83cb3be](https://github.com/rostools/r-cubed-advanced/commit/83cb3bee428becd53d9af2947775fdf6127fe90b))

- *(sessions)* Use function we created earlier to right join
  ([203f509](https://github.com/rostools/r-cubed-advanced/commit/203f5096d056785a305173a3b20a42860778b978))

- Remove website session
  [#181](https://github.com/rostools/r-cubed-advanced/pull/181)
  ([668e95d](https://github.com/rostools/r-cubed-advanced/commit/668e95d9417992538c89ef48c249bcde1f205c97))

- Remove references to renv from appendix files
  ([a8078ae](https://github.com/rostools/r-cubed-advanced/commit/a8078ae9e8fb4fac9bcb7ffce5e2bbf6921154c3))

- Major rewrite of collab session by removing renv
  ([90bc174](https://github.com/rostools/r-cubed-advanced/commit/90bc1742f344563fd839eb858b4d65c0b2d95dd0))

- Remove references to renv from other sessions
  ([98c53a7](https://github.com/rostools/r-cubed-advanced/commit/98c53a7a90206688b72dabb2462a81370d8c4aac))

- Don't cover renv so we can do project work
  [#185](https://github.com/rostools/r-cubed-advanced/pull/185)
  ([0088462](https://github.com/rostools/r-cubed-advanced/commit/0088462f4b4a5fd483da2106ac57837271f7bcb4))

- Update link and name of DDEA
  ([355cc87](https://github.com/rostools/r-cubed-advanced/commit/355cc871dd3882ad6947dd8a8e7045eede43c836))

- Minor text edits to `index` for clarity and readability
  [#216](https://github.com/rostools/r-cubed-advanced/pull/216)
  ([594d4be](https://github.com/rostools/r-cubed-advanced/commit/594d4be954f2ffd73ce6215c6ef32fcac8506265))

- Minor text edits to `schedule` for clarity and readability
  [#217](https://github.com/rostools/r-cubed-advanced/pull/217)
  ([780cb5d](https://github.com/rostools/r-cubed-advanced/commit/780cb5d34440e4ede2cc7d35f89ebe9f1487f9c3))

- Minor edits to `introduction` for clarity and readability
  [#218](https://github.com/rostools/r-cubed-advanced/pull/218)
  ([c4d52e8](https://github.com/rostools/r-cubed-advanced/commit/c4d52e8c7c1a0b9573e2089a731c5ba2d149699c))

- Minor edits to `smoother collaboration` for clarity and readability
  [#224](https://github.com/rostools/r-cubed-advanced/pull/224)
  ([d329648](https://github.com/rostools/r-cubed-advanced/commit/d329648942f0f299c865ebd1619e244965427642))

- Edits after a review of the pipeline section
  [#211](https://github.com/rostools/r-cubed-advanced/pull/211)
  ([7f0df68](https://github.com/rostools/r-cubed-advanced/commit/7f0df68db95deb84f6117a2ea7b4d3173f24763a))

- Split exercises so they aren't so big
  [#229](https://github.com/rostools/r-cubed-advanced/pull/229)
  ([1145212](https://github.com/rostools/r-cubed-advanced/commit/1145212147993b6045e5e7911feb92e3a2fd57ae))

- Move adding to DESCRIPTION for styler out of reading
  ([49b3160](https://github.com/rostools/r-cubed-advanced/commit/49b3160fbdcf6e5e02b2762ced5fb5702a49a4b8))

- Minor text edits to the first part of `pipelines`
  [#230](https://github.com/rostools/r-cubed-advanced/pull/230)
  ([d823e1c](https://github.com/rostools/r-cubed-advanced/commit/d823e1c144f855fd45d1d3b01ed1ab5dac431069))

- Add discord and FAQ include docs and add them to intro
  ([a7c7740](https://github.com/rostools/r-cubed-advanced/commit/a7c77404820babfe5fd9cc9fc8f7a3770fc4fe8a))

- Edit "re-run" to "rerun"
  ([642899d](https://github.com/rostools/r-cubed-advanced/commit/642899d268262f0f50a016deba8abb8a47111da0))

- Reviewed and add some edits to some pages
  [#234](https://github.com/rostools/r-cubed-advanced/pull/234)
  ([c460a3d](https://github.com/rostools/r-cubed-advanced/commit/c460a3d42fe5bbd532a4172ce2fbef9bf5ccae9f))

- Incomplete slides
  ([9e7f332](https://github.com/rostools/r-cubed-advanced/commit/9e7f33210bb1b6ddcf432724a5cdeaf8e3f52216))

- Expanded on intro slides
  ([d1716b5](https://github.com/rostools/r-cubed-advanced/commit/d1716b5c244ac09c93b87b95b302c4a4a11b3cfe))

- Edits to tidymodels section
  [#235](https://github.com/rostools/r-cubed-advanced/pull/235)
  ([24c532b](https://github.com/rostools/r-cubed-advanced/commit/24c532bcebd948844a9799970f32c90f3fe37f3e))

- Remove this item from slides, not relevant
  ([4771f5b](https://github.com/rostools/r-cubed-advanced/commit/4771f5bdcabbfc06723b1cbb7c2ebe5713d9efd9))

- Small fixes to intro slides
  ([4e465fa](https://github.com/rostools/r-cubed-advanced/commit/4e465faaf420fcff5d355f4d34b6da5bbfba94a2))

- Don't have this show up in code appendix
  ([25b1c80](https://github.com/rostools/r-cubed-advanced/commit/25b1c80bcce9599ee0d77537979de735ba31f2fb))

- Add some text to run styler in targets file
  ([33167e5](https://github.com/rostools/r-cubed-advanced/commit/33167e59cddc29c5c630470d9978432a18167b58))

- Ignore all files called `_targets.yaml`
  ([8a4679f](https://github.com/rostools/r-cubed-advanced/commit/8a4679f5ff4ba55443112f169cf041fadb01f8fe))

- Forgot to add this sticky up note
  ([46fdb04](https://github.com/rostools/r-cubed-advanced/commit/46fdb04561f4acbbbf08bf4f9b268c47db7de22a))

### 💄 Styling

- *(preamble)* Small edit to use default format for code block
  ([735897e](https://github.com/rostools/r-cubed-advanced/commit/735897ee76056cd8db0515ee440efae75c4ae71d))

- Show where code should be written in
  ([86ed669](https://github.com/rostools/r-cubed-advanced/commit/86ed6697a166e09f696cb2d431b98369e5c7e02e))

- Don't need these Mermaid settings anymore
  ([015e11f](https://github.com/rostools/r-cubed-advanced/commit/015e11fa53b0a68cd30a64ee55be4d312d8db6d3))

- Add cover image for landing page
  ([5120244](https://github.com/rostools/r-cubed-advanced/commit/5120244b36906b61d080186333a35ceaaa66b4be))

- Use a navbar for the website
  ([d9ff60c](https://github.com/rostools/r-cubed-advanced/commit/d9ff60cedb9dec204314363c47707edc3df63698))

- Use different fonts
  ([a44cf42](https://github.com/rostools/r-cubed-advanced/commit/a44cf42e040ee9ce0516a11258ffe2c8e04780c0))

- Add book emoji to reading task
  [#221](https://github.com/rostools/r-cubed-advanced/pull/221)
  ([80e453e](https://github.com/rostools/r-cubed-advanced/commit/80e453ee94d00b03f37646e3d582e4bd45f7d0e4))

- Add emojis to specific sections
  ([218b345](https://github.com/rostools/r-cubed-advanced/commit/218b3457e4298336c39509630d99a4e0687a4875))

- Use teacher emoji for instructor note
  ([7555684](https://github.com/rostools/r-cubed-advanced/commit/75556840486125b58378540ffeadca76d93420a6))

- Use emojis for specific sections
  [#222](https://github.com/rostools/r-cubed-advanced/pull/222)
  ([87de55f](https://github.com/rostools/r-cubed-advanced/commit/87de55f455020b62f114961ef1752add346b4266))

- Missed an emoji for an instructor note
  ([f5db616](https://github.com/rostools/r-cubed-advanced/commit/f5db616cac441c32c069dd04e04d3920766c322b))

- Ran styler and reformatted markdown
  ([da36df0](https://github.com/rostools/r-cubed-advanced/commit/da36df0beadcbc79452e122a7c11419b7e815a5e))

- The output doesn't need to extend into the right
  ([3db15ef](https://github.com/rostools/r-cubed-advanced/commit/3db15ef87c65c39871a3573fcfaaf4a22dfaa132))

- Set Mermaid's edge colour to gray
  ([6f00845](https://github.com/rostools/r-cubed-advanced/commit/6f0084533a58e136a71965a2c3cfae1d2c507b6f))

- Should be `r3-theme-html`
  ([5c204bd](https://github.com/rostools/r-cubed-advanced/commit/5c204bd54332bc9e4809dae7092533a85fb99ccc))

- Use minimal callout block for stick reminder
  ([faa250a](https://github.com/rostools/r-cubed-advanced/commit/faa250a4379b266095839288f77a09727b5ce74f))

- Add sticky note callout blocks at end of exercises
  ([d727d03](https://github.com/rostools/r-cubed-advanced/commit/d727d03898cb02602c84bb121a13212d0b469aab))

- Reformat Markdown files
  ([7af4598](https://github.com/rostools/r-cubed-advanced/commit/7af4598b8c2a2cce269659e8fdabef57bdd56be9))

- Add Console header to code chunk
  ([972788b](https://github.com/rostools/r-cubed-advanced/commit/972788be026ca460f8824cb8ffe574f7e15ee710))

### 👷 CI/CD

- Add workflow to auto-add PRs and Issues to board
  [#179](https://github.com/rostools/r-cubed-advanced/pull/179)
  ([d419276](https://github.com/rostools/r-cubed-advanced/commit/d419276b5ca47542e8d622530657f111ae1cacd2))

### 👩‍💻 Miscellaneous

- *(appendix)* Lintr isn't used, nor needed, removed from appendix
  [#191](https://github.com/rostools/r-cubed-advanced/pull/191)
  ([6ee619a](https://github.com/rostools/r-cubed-advanced/commit/6ee619ac7073f2aefadbc56f46b7e2cdac0c8463))

- *(sync)* Created local '.github/workflows/assign-pr-to-creator.yml' from
  remote '.github/workflows/assign-pr-to-creator.yml'
  ([93b8ecf](https://github.com/rostools/r-cubed-advanced/commit/93b8ecfd7c81c764dd2bc68944b3ea6c6beffb84))

- This is in the Quarto theme now
  ([53e009a](https://github.com/rostools/r-cubed-advanced/commit/53e009aefda9dc52e4e8651bc9be3a40776c8a80))

- Update the version number
  ([69ac7c5](https://github.com/rostools/r-cubed-advanced/commit/69ac7c586bc4ddfe6fbaa34920e817f77aaad57a))

- Remove use of renv for building site
  [#180](https://github.com/rostools/r-cubed-advanced/pull/180)
  ([23a8e85](https://github.com/rostools/r-cubed-advanced/commit/23a8e85b71b85d1c76dcf4dc08e0e12a408a5e12))

- Add vscode settings to project
  [#178](https://github.com/rostools/r-cubed-advanced/pull/178)
  ([89d619d](https://github.com/rostools/r-cubed-advanced/commit/89d619dfd5b42bc046a5d33b02c1e206ae16af1f))

- Remove renv dependency
  ([d48ec78](https://github.com/rostools/r-cubed-advanced/commit/d48ec78e8b97a7bf48cb84a1816ce1e1e10e1206))

- Add dependencies for the helper function
  ([e2599c3](https://github.com/rostools/r-cubed-advanced/commit/e2599c3b7f79f8a17f0dcf5dfa8aabe797d15f0a))

- Need some system packages to be installed
  ([1bb685e](https://github.com/rostools/r-cubed-advanced/commit/1bb685e8818893f85486bb13db38448a19dac5f1))

- Trim down on the number of dependencies
  [#183](https://github.com/rostools/r-cubed-advanced/pull/183)
  ([0997582](https://github.com/rostools/r-cubed-advanced/commit/0997582ca7f7725cabbe8b933fcf46a3798a9fae))

- Small edits, fixes, and aesthetic improvements
  [#192](https://github.com/rostools/r-cubed-advanced/pull/192)
  ([20d106a](https://github.com/rostools/r-cubed-advanced/commit/20d106aafe6c0b3e931bc0124d1964d40c47622d))

- Soft, relative link of extensions allows slides to be generated normally
  ([508a407](https://github.com/rostools/r-cubed-advanced/commit/508a4071269c5fa0ba0dd2566a3ceddf65ba41a8))

- Don't need these anymore
  ([7cc23a4](https://github.com/rostools/r-cubed-advanced/commit/7cc23a4a9a925a895eca92391d4f23d7c6ce5f01))

- Remove and add TODO, plus small format fixes
  ([5f7cae5](https://github.com/rostools/r-cubed-advanced/commit/5f7cae5763eed397b8fd75339c0b3ac6a8162ae5))

- Ignore HTML slides
  ([1503a54](https://github.com/rostools/r-cubed-advanced/commit/1503a5448684ff56f833ea5e0d4cf4310dad6c76))

- Set code output width to fit screen better
  ([b454052](https://github.com/rostools/r-cubed-advanced/commit/b454052df931de9ff2264c838f0f32071004d62f))

- This isn't used anymore
  ([dfbacf4](https://github.com/rostools/r-cubed-advanced/commit/dfbacf44b8203300ab8d868324d77bc093fca6a8))

- Remove contribute banner, not really needed anymore
  ([f3889c3](https://github.com/rostools/r-cubed-advanced/commit/f3889c32dd9ad7d8d58922f967b92de7000fd978))

- Move knitr options into extension
  ([15e4ba8](https://github.com/rostools/r-cubed-advanced/commit/15e4ba87dcab791afafa4004dd689645ebcbf6d6))

- Add Anders as author
  ([5c9084c](https://github.com/rostools/r-cubed-advanced/commit/5c9084cb6129abd5dd76d9fcacfbbc295527bdba))

- Regenerate the `package.bib` file
  ([8411b8f](https://github.com/rostools/r-cubed-advanced/commit/8411b8f23e3f47f6241b55b1c2dd88a4c291da4d))

- Add vscode snippet file with standard snippets for course
  ([4c6ecaa](https://github.com/rostools/r-cubed-advanced/commit/4c6ecaac82ba968e76bd72223192fe3904cab797))

- Add snippet to insert R package Markdown syntax
  ([bf845a0](https://github.com/rostools/r-cubed-advanced/commit/bf845a045f116ebbb6f9e17a8358ad0b51949e0f))

- No longer need this file
  ([bd5f08d](https://github.com/rostools/r-cubed-advanced/commit/bd5f08d73b835cdc623b017138f01b125a55dbd6))

- Add vscode snippets to insert specific sections
  ([8517518](https://github.com/rostools/r-cubed-advanced/commit/8517518db99797e57b8ebd50fcf34d0c391f3cca))

- Add \_sticky_up tip to reading task snippet
  [#225](https://github.com/rostools/r-cubed-advanced/pull/225)
  ([7048bdd](https://github.com/rostools/r-cubed-advanced/commit/7048bddabe817539f8f0d301f856d39662273c7b))

- Fix some typos in the snippet for exercises
  ([c323b1c](https://github.com/rostools/r-cubed-advanced/commit/c323b1c14c75e3e0c85e17e4c04e734f0cfce5c8))

- Wrong word used in justfile recipe
  ([3440d2d](https://github.com/rostools/r-cubed-advanced/commit/3440d2dad15d2a2159afd7fadd51531767fd1094))

- Add `.gitignore` files to various folders
  ([75738ed](https://github.com/rostools/r-cubed-advanced/commit/75738ed30cb4df2600f71b4e0ad0ebbce5d8d5af))

- Regenerated the `packages.bib` file
  ([c890238](https://github.com/rostools/r-cubed-advanced/commit/c8902388ab34c8f57d3239e8052204dbe78a4b68))

- Remove left over `extras.qmd` file
  ([7e83659](https://github.com/rostools/r-cubed-advanced/commit/7e83659c8421b8bd76a111660aa7de765af18489))

- Don't need these anymore
  ([04018a4](https://github.com/rostools/r-cubed-advanced/commit/04018a4509012f58e5a35d3197c5e5f1a8d3824d))

- Don't need this file anymore
  ([71336b0](https://github.com/rostools/r-cubed-advanced/commit/71336b0f23aecf294639694f4bb2d2ea11d357d2))

- Add references to articles on reproducibility
  ([679810a](https://github.com/rostools/r-cubed-advanced/commit/679810ad1c560618673bb48033e7f3ccff562e52))

- Rename file to use `-` instead of `_` in path
  ([c6b4403](https://github.com/rostools/r-cubed-advanced/commit/c6b440368d57d8c129da891f4370591442a3c5b4))

## [2023.11.08](https://github.com/rostools/r-cubed-advanced/compare/v2022.12.07..v2023.11.08) - 2023-11-10

### 🐛 Fixes

- Typo in link. Closes #109
  ([c7d69cd](https://github.com/rostools/r-cubed-advanced/commit/c7d69cd1ad5555732984e7548d8d5418b7265ef0))

## 2022.12.07 - 2022-12-12
