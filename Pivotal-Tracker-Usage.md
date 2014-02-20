[Pivotal Tracker Project Page](https://www.pivotaltracker.com/projects/733829) 

* [Story Definitions](#wiki-story-definitions)
* [Developing a Story](#wiki-developing-a-story)
* [Testing a Story](#wiki-testing-a-story)
* [Signing Off a Story](#wiki-signing-off-a-story)
* [Raising and Fixing Bugs](#wiki-raising-and-fixing-bugs)

***

## Story Definitions

The title should be in the format "As a {role} I would like {requirement} so that {reason}."
This is fairly standard agile/scrum; it is a good way to identify the reason for doing something, helping to have the right viewpoint when making design/UI decisions.

The story description should be a list of acceptance criteria. These detail exactly what is required to meet the needs of the user, and should document the requirements enough that the functionality can be tested before handing it back to the requester to make sure it does what they expect it to.

Stories should be slice through, i.e. completing that story in isolation should provide the user a new piece of functionality. Stories should define manageable chunks of work, so usually a single requirement.

## Developing a Story

There should be an owner defined for the story. They don't necessarily have to do all the work, but they are responsible for making sure it gets done.

### When picking up a story

1. Make sure the owner is defined
2. Click **Start**
3. Create tasks for every piece of work needed to meet the acceptance criteria. Often these are split across the layers in the application (database, java, html/css, javascript), but this depends on the acceptance criteria.
4. If more than one person will work on a story, either assign all the tasks up front (e.g "Create form validation - RS TO DO") or just the initial task each will work on.

At this point, you may spot there are some gaps in the story definition, or things that just don't work.
If so, before starting, speak to the person who wrote the story to clarify the acceptance criteria.

### When Working on a story

1. When starting a task, change the description from "TO DO" to "IN PROGRESS"
2. Any git commit comments should be prefixed with the story number in the format [#12345] so they get picked up in the story activity
3. When completing a task, change the status to "DONE" and check the completed checkbox (the task goes green)

### When completing a story

1. Review the acceptance criteria to make sure all have been met
2. Review the user functionality to make sure there is nothing broken or out of place
3. Review the code to make sure it is clean, spelled correctly, doesn't have unused variables/methods, etc.

Once you are happy, click the **Finish** button. Do not click Deliver at this point.

### Why do all this?
* For the same reason we are making ROMS - we don't need to ask how you are getting on with a story, we can see.
* Tasks are a good way of doing a little bit of thinking up front to understand how to tackle the changes.
* The breakdown can be reviewed to make sure the story has been understood and is not missing some critical functionality. 
* It flags when a story has been underestimated, or under-spec'd.
* Stories can be shared between people.

## Testing a Story

Someone who did not develop the story should test it.

To start, click the **Deliver** Button, then start the review.

### Functional review

First, read over the story to make sure you understand it. If there are things you are not clear on, speak to the person who wrote the story to clarify the acceptance criteria. However, this is generally not the time to change the acceptance criteria. If there are gaps big enough to make the functionality unusable (that the story owner and developer have both missed), both should be involved in the conversation before raising any additional tasks. The usual course is to test the story as the acceptance criteria specifies and a future story will be created to add to or improve the functionality.

Next, confirm each of the acceptance criteria has been met.

Put yourself in the shoes of a user:
* The daft user: is there anything about the page that is confusing or unexpected?
* The perfectionist: is there anything misaligned, inconsistent or generally less pleasing to the eye than it might be? How does it look in other browsers?
* The hacker: are you able to do things that break the application, causing error messages, etc?
 * Can you write letters in a field that should only be able to take numbers?
 * Can you leave mandatory fields unfilled or write text longer than the database allows?
 * Can you break security restrictions that may apply?
 * Can you click around enough that the application goes into an invalid state?

For each failure found, create a task (note: not a comment) in pivotal tracker so it can be recorded and fixed.

### Code Review

* Is the code well formatted?
 * Java should have been formatted
 * HTML should be written so that pairs of tags are indented equally
* Are there spelling mistakes?
* Within reason, does the HTML pass w3c validation?
* Is there any unused code, or stray debug code left lying around? Chunks of commented out code are a fail too.
* Is there an opportunity to reuse code? Is the implementation consistent with other parts of the application?
* Has the developer missed a trick to make the code more efficient or less verbose?

Developing code is a learning process for everybody involved. Looking to learn from your colleagues benefits you and improves the quality of the application.

At this point, if there are failures, the click the **Rejected** button, otherwise it is passed back to the story owner for them to do final checks if they require before signing off.

## Signing Off a Story

Once testing is complete, the story should go back to the person who wrote it. This is their last chance to make sure their acceptance criteria has not been misinterpreted. If all is good, click the **Accepted** button - the story is now marked as completed.

See also the [Pivotal Tracker Help](https://www.pivotaltracker.com/help/gettingstarted) for the story workflow.

## Raising and Fixing Bugs

If a failure (similar to the ones that would result in a story fail) is found when there is no open story (i.e. not in dev or testing) which we can pin it to, we should raise a bug. If there is an open story, it should be added as a failure task on the story.

A bug should:
* Document a single fail case - similar to a fail task on a story under test.
* Be something that is not working/looking as has been previously specified. If no story has ever been written to ask for that functionality it is not a bug - a new story should be created and go through the usual review process.


### Raising Bugs 

A bug does not need to follow the same conventions as a story, since the reason for having it work that way has already been documented in the original story. 

If applicable, you might want to recreate it yourself so you are clear on what exactly you did to get it to fail.

The features are:
* A descriptive title.
 * Good: "The volunteer create button is missing"
 * Bad: "Bug" or "Not working"
* A description of the problem
 * What steps the developer should take to recreate it - don't assume the developer knows what you are talking about. This might include exact values entered into a form.
 * What happened, what you expected to happen.
 * Full urls of failing pages. If it is a broken link, the url of the page that linked to it.
 * Full text of any error page. It may be gibberish to you, but the screeds of text can be essential to the developer.
* Attach screenshots if it helps to clarify layout issues.

### Fixing Bugs

As per story development, mark it as in development. Generally, if the bug is for a single failure there is no need to do any task breakdown.

If you are unable to recreate the bug, or explain how it happened, try to get in contact with the bug raiser to see if there is any more information they may have to help.
