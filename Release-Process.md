# Pull Request Testing Procedure 
## Developers

For each pull request
- Include a brief description of how the fix works (feel free to include screenshots if relevant)
- Include a list of recommended "bare minimum things to test"
- Screenshots can be helpful

## Testers
- Use a fresh install when testing
- Review the Features page (/admin/structure/features) to see how the default state of features are affected by the code changes
- Review the branch on a Staging environment to see how the Features default state is affected
- Run the UG Simpletest tests
- If available, go through the list of bare minimum tests recommended by the developer
- Review the Simpletest code and make sure the test makes sense
- Review the code that fixes the issue and make sure it makes sense 
   - e.g. no security issues, covers the situation, seems like a sensible fix, etc.
- Try to break all the things!  
- Go through any user stories that might be affected by this change 
   - eg. if the change adds a new field, then try creating a new node, saving it, looking at how that node displays with the new field in all displays
