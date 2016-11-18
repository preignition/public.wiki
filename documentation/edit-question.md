# Editing question

Pre-ignition survey questionnaires can be edited directly from within the `pre-ignition` app, provided that you are logged-in with an `admin` or a `dev` account.

![example of editing a question.](https://github.com/preignition/public/wiki/images/edit-question.png)*Editing a question*


In order to activate the editing mode, `ctrl+click` on the question you want to edit. The page will then show a new view where question attributes can be modified (e.g. `label`, `placeholer`, `options` for multiple choice questions).


To commit your changes, click on the `save changes` button.


To go back to you the previous questionnaire section, click on the browser `back` arrow (or on the `next` arrow to edit the same question again). Editing question feature uses browser history to allow this. 

## Known problems and things to do
At the time of writing (may 13 2016), this feature is very much beta and not untested and focuses mainly on question text (label and placeholders).


- [ ] performance of `saving changes` is very poor. The way the [questionnaire definition is loaded will need to be revised](https://gitlab.com/christophe-g/pre-ignition/issues/16)
- [x] it is not yet possible to add/remove question or options
- [x] it is not possible to reorder options
- [ ] only individual question can be edited (as opposed to sections or the full questionnaire)
- [ ] html5 [field attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input) are not yet editable
- [x] option key is always readonly. It should be editable for new options.
- [ ] when we `ctrl+click` on a radiogroup, the value is changed - this should be prevented as we want to edit the question and not change the value.
 

