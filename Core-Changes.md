# Core Changes

This page maintains the log of all the core changes that we made in the core code of edx-ora2.


***

## 1. Move PhilU ORA tables functionality in ADG ([PR](https://github.com/OmnipreneurshipAcademy/edx-ora2/pull/5)) ([LP-2611](https://philanthropyu.atlassian.net/browse/LP-2611))
A custom designed table needed to be added in the Open Response Assessment as a result of which following changes had to be implemented. 

### Following files were updated, the specific changes can be viewed in the PR:
> Templates
1. openassessment/templates/openassessmentblock/edit/oa_edit_prompt.html
1. openassessment/templates/openassessmentblock/edit/oa_edit_prompts.html
1. openassessment/templates/openassessmentblock/oa_submission_answer.html
1. openassessment/templates/openassessmentblock/response/oa_response.html
> Static
1. openassessment/xblock/static/js/src/lms_index.js
1. openassessment/xblock/static/js/src/studio/oa_container.js
1. openassessment/xblock/static/js/src/studio/oa_container_item.js
1. openassessment/xblock/static/js/src/studio/oa_edit_prompts.js
1. openassessment/xblock/static/js/src/studio_index.js
> Python
1. openassessment/xblock/openassessmentblock.py
1. openassessment/xblock/schema.py
1. openassessment/xblock/validation.py

### Following new files were created, the contents can be viewed in the PR:
> Templates
1. openassessment/templates/openassessmentblock/edit/oa_edit_table_prompt.html
1. openassessment/templates/openassessmentblock/edit/partial/widget_templates.html
> Static
1. openassessment/xblock/static/css/table_builder.css
1. openassessment/xblock/static/js/src/adg/lib/helpers.js


***

## 2. Design of ORA Table is getting disturbed ([PR](https://github.com/OmnipreneurshipAcademy/edx-ora2/pull/8)) ([LP-2679](https://philanthropyu.atlassian.net/browse/LP-2679))
The ORA table was not rendering correctly in Safari browser. The reason was that if there was change in the stacking context then upon re-rendering an error occurred due to which the caption jumped to the bottom of the table. The solution was to detach the caption and prepend it to the table. Hence, following changes were made.

added below mentioned code in _openassessment/xblock/static/js/src/adg/lib/table_builder.js_ at line **294**.

```
var checkbox = $(this).find('input[type=checkbox]');
onClickCheckbox(checkbox, $(table), $(table).find('caption'));
```
following code at line **365**
```
var table = _this.find('table');
var caption = _this.find('caption');
onClickCheckbox(checkbox, table, caption);
```
and added a function at the EOF to prepend the caption.
```
function onClickCheckbox (checkbox, table, caption) {
    if($.browser.safari) {
        checkbox.click(
            prependCaption
        );

        function prependCaption() {
            caption.detach();
            table.prepend(caption);
        }
    }
}
```


***

## 3. Admin/Author is not able to delete default ORA Prompt ([PR](https://github.com/OmnipreneurshipAcademy/edx-ora2/pull/12)) ([LP-2733](https://philanthropyu.atlassian.net/browse/LP-2733))
ORA, by default had a prompt which if deleted caused an error. This functionality had to be changed so that the default prompt was allowed to be deleted and an ORA with just table could be created. As a result following changes were made:

1. In _openassessment/xblock/openassessmentblock.py_ file below piece of code at line **856**
```
self.prompt = value[0]['description']
```
was replaced with 
```
if value[0]['prompt_type'] == 'html-control':
    self.prompt = json.dumps([value[0]])
else:
    self.prompt = value[0]['description']
```
2. In _openassessment/xblock/validation.py_ file following pieces of code were removed:

a list at line **144**
```
answers = []
```
a loop at line **148**
```
for example in examples:
    if example.get('answer') in answers:
        return False, _('Each example response for learner training must be unique.')
    answers.append(example.get('answer'))
```