# Admin Panel: Survey Management

The Survey Management view is designed to administer surveys. It is comprised of 5 views: 
- [Surveys](#surveys)
- [Sections](#sections)
- [Questions](#questions)
- [Glossary](#glossary)
- [Feedback](#feedback)

>![screenshot of survey management view.](https://github.com/preignition/public/wiki/images/survey-management.png)*screenshot of survey management view*

## Surveys 
Survey comprises of sections, which themselves contain questions. The survey management tool allow composing, organizing and defining new surveys. This view has 4 tabs: 

### Main
Under the main view, it is possible to provide a name, a description and tags used to categorize the different surveys. Each survey has a primary language, and also languages under which the survey is being translated.
The `TEST` button allow user to live test existing survey. 

>![screenshot of survey main tab.](https://github.com/preignition/public/wiki/images/edit-survey-main.png)*screenshot of survey main tab*

### Compose
Use this view to drag and drop existing sections so as to build the structure of the survey. 

### Build
Builds are snapshots of survey definitions. They play the role of survey versioning. Changes in survey questions or survey sections are effective once applied in a new build.

A table shows the list of the latest build - with a floating menu allowing to delete or rolling back the active survey to an older version. 

>![screenshot of survey build.](https://github.com/preignition/public/wiki/images/edit-survey-build.png)*screenshot of the survey build*

### Translation
*Yet to implement!*

## Sections
Similar to the `survey view`, this time to administer `sections`. Compositing the content of a section also work by selecting existing questions, dragging them to the section `drop zone`.

A live edit view is under construction. It should speed up and simplify section composition.

>![list of sections.](https://github.com/preignition/public/wiki/images/edit-section-list.png)*section management tool, filtered by `prof` key word*

## Questions
A view to define questions.

>![edit a question.](https://github.com/preignition/public/wiki/images/edit-question.png)*edit a question*

## Glossary
*Yet to implement!*

Some survey terms need a clear definition. THe glossary is where those terms are given a definition (and a translation when/if the survey if used in several languages).

## Feedback
View and filter user feedback.
