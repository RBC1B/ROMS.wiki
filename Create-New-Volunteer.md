# As a volunteer department helper I want to be able to create new volunteers from the received volunteer forms so they can be processed and assigned

## Acceptance Criteria

* The user should fill in a web form with a layout similar to the S-82 Regional Building Committee Volunteer Application
* The New application/Update of personal data checkboxes on the paper form are not required
* On the blur event of the forename (field 1(a), part 2) we should try to find a matching person
 * Search for exact match first and last names in the existing persons table
  * If there are matches display the list of people: Surname, forename and congregation
  * User should be given the the option to select a match, or ignore them
   * If user selects a person that is already a volunteer, redirect to the volunteer edit form
   * If a user selects a person that is not a volunteer, pre-fill the form. Changes to these pre-filled values will cause the person to be updated
* The date fields 2(a), 2(b) should use a date picker
* Name of mate (field 6) should be displayed as two input boxes: surname and forename. 
 * On the blur event of the forename we should try to find a matching person in the existing persons table
  * If there are matches display the list of people: Surname, forename and congregation
  * User should be given the the option to select a match, or ignore them
* Emergency contact (field 6) should be displayed as two input boxes: surname and forename. 
 * On the blur event of the forename we should try to find a matching person in the existing persons table
  * If there are matches display the list of people: Surname, forename and congregation
  * User should be given the the option to select a match, or ignore them
  * If a user selects a person we should pre-fill the phone and address fields. These should not be editable.
   * A note on the form should indicate that to edit the emergency contact details they will need to edit the person (out of scope: the volunteer view form will have a link to the emergency contact person/volunteer page)
 * The emergency contact relationship should be a dropdown option.
* the congregation field should be a type-ahead. 
 * We should force the user to select something from the typeahead

## Implementation Notes

* It is a known trade-off that we don't follow web form best practice for this form. Following the layout of the paper form should make entry checking easier.
* There is currently no field to indicate the volunteer has checked the box to request they help in disaster relief - **TBD**: agree to additional field in volunteer table.
* Possible datepickers to play with: http://www.eyecon.ro/bootstrap-datepicker/ or http://jqueryui.com/datepicker/#dropdown-month-year . Ideally, this allows the user to type in the date first since this will be faster for them.
* Trade/profession entry is out of scope
* Person search uri should be /persons/search?forename=?&surname=, the response should be in JSON containing the full person information including the congregation name. **TBD**: we need to move the congregationId field from the volunteer to the Person table
* Suggested type ahead implementation http://twitter.github.com/bootstrap/javascript.html#typeahead  . This should be powered by a congregations ajax handler returning JSON data

## Task Breakdown

* Create Hibernate PersonDao to support search - Rahul - DONE
* Create Person search handler - Oli IN PROGRESS
* Create new Volunteer edit form display - Oli IN PROGRESS
* Create new volunteer submit handler - Oli TODO
* Style edit form - Ben TODO
* Add date pickers for dates
* Add Person search form for field 1 
 * Add javascript on blur & basic popup functionality - Oli TODO
 * Style person selector popup - Ben TODO
* Add Person search form for field 6 
* Create congregation type ahead handler - Rahul TODO
* Add congregation tyepahead to form
