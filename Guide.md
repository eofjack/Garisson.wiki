Do best to follow Python guide: https://www.python.org/dev/peps/pep-0008/

Program with these things in mind:
1. easy to debug
2. easy to understand
3. easy to re-use 
4. fewer lines of code are better 
5. fewer dependencies are better


# Naming
**Class names** should normally use the CapWords convention.  
**Function names** should be lowercase, with words separated by underscores as necessary to improve readability.  
**Variable names** should be lowercase, with words separated by underscores as necessary to improve readability.  
  
longer names that are descriptive should be favored of shorter names that are vague. Helps with readability and name collision. 

# Things to avoid
### Global variables  
 - only used as last resort. If possible, never use them.  If there is a bug involving that global variable, it would be difficult to tell what function or line of code could be manipulating that global.   
### Huge functions  
 - break large functions into multiple smaller functions. Large functions make it difficult to debug, understand and more likely for code duplication. If you can break large functions into small functions that are able to be re-used in other scenarios, please do. 






