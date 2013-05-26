[Pivotal Tracker Project Page](https://www.pivotaltracker.com/projects/733829) 

## Story Definitions

The title should be in the format "As a <role> I would like <requirement> so that <reason>."
This is fairly standard agile/scrum; it is a good way to identify the reason for doing something, helping to have the right viewpoint when making design/UI decisions.

The story description should be a list of acceptance criteria. These detail exactly what is required to meet the needs of the user, and should document the requirements enough that the functionality can be tested before handing it back to the requester to make sure it does what they expect it to.

Stories should be slice through, i.e. completing that story in isolation should provide the user a new piece of functionality. Stories should define manageable chunks of work, so usually a single requirement.

## Developing a Story

There should be an owner defined for the story. They don't necessarily have to do all the work, but they are responsible for making sure it gets done.

### When picking up a story

1. Make sure the owner is defined
2. Click start
3. Create tasks for every piece of work needed to meet the acceptance criteria. Often these are split across the layers in the application (database, java, html/css, javascript), but this depends on the acceptance criteria.
4. If more than one person will work on a story, either assign all the tasks up front (e.g "Create form validation - RS TO DO") or just the initial task each will work on.

### When Working on a story

1. When starting a task, change the description from "TO DO" to "IN PROGRESS"
2. Any git commit comments should be prefixed with the story number in the format [#12345] so they get picked up in the story activity
3. When completing a task, change the status to "DONE" and check the completed checkbox (the task goes green)

### When completing a story

1. Review the acceptance criteria to make sure all have been met
2. Review the user functionality to make sure there is nothing broken or out of place
3. Review the code to make sure it is clean, spelled correctly, doesn't have unused variables/methods, etc.

### Why do all this?
* For the same reason we are making ROMS - we don't need to ask how you are getting on with a story, we can see.
* Tasks are a good way of doing a little bit of thinking up front to understand how to tackle the changes.
* The breakdown can be reviewed to make sure the story has been understood and is not missing some critical functionality. 
* It flags when a story has been underestimated, or under-spec'd.
* Stories can be shared between people.

