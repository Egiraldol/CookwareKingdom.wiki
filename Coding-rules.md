[Home](https://github.com/Egiraldol/CookwareKingdom/wiki)

# Routes:
- Use the “Router for the simple controller” route method
- Routes will only be responsible for invoking controller methods
- Every route must be associated with a controller

# Controllers:
- Define the return types of functions
- Define the types of function arguments
- Function names should not be redundant
- Always import at the top, do not use full paths
- Not have reusable controllers
- Package all the data that is sent to the view in an associated array
- Do not define elements of the visual layer
- Never do an echo in a controller

# Views:
- Every view must extend the app layout
- All views must be Blade
- Views should not have a PHP tag
- Get methods must be implemented

# Models:
- Make attribute comments
- Use fillable for attributes that can be assigned in bulk
- The getters and setters of all attributes
- Define return type of getters and setters
- Define the type of setter arguments
- Perform a function for validations