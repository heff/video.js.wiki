This guide outlines a process for responding to _new_ video.js issues. The goal is to improve issue management and help people to feel heard, even if a project maintainer can't immediately address the issue.

__One rule: Don't say anything negative.__ It never helps anyone.

## What kind of issue is it?

### Case: Pull request
We have a separate process for managing pull requests.

    --> say "Thank you! This will be reviewed by other contributors as soon as possible. 
        Please be sure all tests are passing in all targeted browsers (IE8+)."

### Case: Non-core project related
Common non-core issues include:
[Plugins](https://github.com/videojs/video.js/wiki/Plugins), 
[Flash Player](https://github.com/videojs/video-js-swf), 
[Videojs.com Website](https://github.com/videojs/videojs.com)

    --> ask them to submit an issue on the specific project  
    --> close issue

### Case: Question
    --> label `question`
    if you can answer the question immediately
        --> answer it
        --> close the issue
    else if more info is needed
        --> label `needs: more info`
        --> ask for the info that's needed
    else
        --> search for and reference any related issues
        --> ping any contributors you think my be able to answer
    if the question seems user-specific
        --> close the issue

[StackOverflow](http://stackoverflow.com/questions/tagged/video.js) is better for questions, but it's fine if they're asked in the issues. We're just more liberal about closing question issues sooner so they don't clutter the issue list. All watchers will still get emails for closed question responses.

### Case: Feature
    --> label `feature`
    if it's already supported through the core or a plugin
        --> link to the docs, source code, or plugin
        --> close the issue
    if the use case is not as clear as possible
        --> ask for more info about the use case and examples if relevant

### Case: Bug
    --> search for duplicate or related issues
    if a duplicate issue is found
        --> reference the duplicate issue
        --> close this issue
    else
        if any of the following info is needed and missing
            --> label `needs: more info`
            --> ask for them to fill in any missing details from the following
> Summary: (short yet concise)  
> Description:  
> What did you do? (steps to reproduce)  
> What happened? (actual results)  
> What should have happened? (expected results)  
> What version of Video.js and any plugins used?  
> What browsers and platforms does this occur/not occur on?  
> Is there a link to an example online?  
> Can a reduced test case be created? (e.g. \[a jsbin](http://jsbin.com/axedog/9999/edit ))  

        if it can be verified
            --> label `bug`
            --> say "I can confirm this" (or something like it)
            --> link to your own example if available
        if there is any other relevant info
            --> link to it, mention it
	