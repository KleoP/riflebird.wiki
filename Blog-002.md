# The creation of Riflebird - 002

I have a GitHub account, KleoP. I have to create a repository for my project. I have to name this repo, not much else to creating one. What's GGP (GitHub Good Practices) for repo names?

[User:bcgov (British Columbia Government?)](https://github.com/bcgov/BC-Policy-Framework-For-GitHub/blob/master/BC-Gov-Org-HowTo/Naming-Repos.md) has a few suggestions: readable, contextual, resuable, brief/short/succinct and follow existing conventions; maybe your company has a way of naming things already, don't make people have to go in and google how to rename a repo. Other advice applies to details about organizational collections of repos. Don't start all repos with something like "BC" because it makes it hard to look through them. They discuss dashes and underscores in names and camel case or not. I did a little more searching and found a [Stack Overflow thread on Repository names](https://stackoverflow.com/questions/19077110/is-it-suggested-to-have-git-repository-names-in-upper-or-camel-case-instead-of-l) with some insights. The question, of course, is closed as "opinion-based", with the suggestion that you rewrite it get factual answers and is followed by Stack Overflow users, with measured reputations, giving their opinions about the question; one offers that he doesn't think "there is a standard convention," and the other agrees with the first and furthers the opinioning by letting us know  he uses the command line and wants fastly typed repo names. From this thread I get the idea that all lower case and dashes is prefered. This can be called kebab-case. I'll use this.

As a beginner, I've been encouraged in coding bootcamp prep work to ask questions on Stack Overflow, but it seems to be an unfriendly place for newbie coders. Newbie coders tend not to know how to search the site very well and this risks asking a repeat questions. What you sometimes wind up seeing in a Google search results are half a dozen different posts from newbie coders. Sometimes these questions contain important trajectories away from the original "accepted" question, like the original was answered 5 years ago for a different version of the software, and someone is trying to implement code that is changed in new versions. This doesn't matter, and the question is still closed as "asked and answered!" Don't worry, at some point you'll find a very useful answer on Stack Overflow, and it will all make sense, the purpose of Stack Overflow; but for now I'm happy to move forward ignoring Stack Overflow, which was not designed for me as I start learning to code.

I looked up "multiple word identififiers" in a [naming conventions article](https://en.wikipedia.org/wiki/Naming_convention_(programming)#Multiple-word_identifiers) on Wikipedia, and it organizes some thought on these. Multi-word identifiers are either

1. Delimeter separated (a nonalphanumeric character, either a dash or an underscore, between words, two-words, two_words)
1. Letter case separated (distinguishing separate words with a change in case of the initial letter, TwoWords, twoWords)

Running through a few posts, the preferred method is to use all lower case word with dashes in between; this is sometimes called kebab-case: two-words. I like underscores; they're treated like a letter in some coding langauge I've used, so I was taught to use them with multi-word names to link words that belong together and dashes to separate different words. As an example, for the multiword variables: cat fur color, cat eye color, cat fur length, I would use cat-fur_color, cat-eye_color, cat-fur_length. In English there are so many possibilities, though. Am I talking about the length of the cat's fur, or the cat's fur length?

(All the details you learn from doing! In Markdown, the hashmark character for a title must be separated by a space from the first word of the title; thank you, Visual Studio Code, for letting me know.

![Heading attempted without a space after the first hashtag.](https://raw.githubusercontent.com/KleoP/riflebird/master/images/markdown-titles_001.jpg)
![Heading attempted with a space after the first hashtag.](https://raw.githubusercontent.com/KleoP/riflebird/master/images/markdown-titles_002.jpg)
)

## Create a new repository for your project

[Let's get this show on the road](https://github.com/new)!

####riflebird repository

**Owner**
KleoP

**Description**
An installation art piece; the landing page is written in Skeleton, generative art will be described in its labels. The installation is the story of a scientist, Margarine A. Bight, and her story is presented as a festschrift to her by her colleagues.

**Public**

**Initialize this repository with a README**
:white_check_mark:

**Add a license MIT License**
For the code only, the artwork and literature is copyright K. Leo Pullin, 2019.

Okay, initial commit. Phew.
1. Got new cheap Windows 10 laptop to code on as my 7-year-old Windows 7 laptop is dying.
2. Signed in to my old GitHub account
3. Joined a project squad on Career Karma.
4. Started 2 blog posts about what I'm doing.
5. Figured out a bunch of stuff in Markdown (headings, lists, images, links)
6. Created my repository, riflebird, with a  README and MIT License
7. Renamed the MIT License to LICENSE-CODE
8. Created a new branch and did a pull request, merged, deleted the branch (was never clear on deleting the branches the first time around)

