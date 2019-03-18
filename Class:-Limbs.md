Limbs class is responsible for holding some major components like Database, Settings and Twig for global access as well as communication between PHP and HTML.

- [initialize](#initialize)
- [getThemeSettings](#getThemeSettings)
- [buildTitle](#buildTitle)
- [buildParameters](#buildParameters)
- [display](#display)
- [displayErrorPage](#displayErrorPage)
- [stretch](#stretch)
- [addTemplateParameter](#addTemplateParameter)
- [getTemplateParameter](#getTemplateParameter)
- [collectTemplateParamters](#collectTemplateParamters)
- [addAddonParameter](#addAddonParameter)
- [getAddonParameter](#getAddonParameter)
- [collectAddonParamters](#collectAddonParamters)
- [initializeCustomFunctions](#initializeCustomFunctions)
- [addDirectory](#addDirectory)

### initialize
Intializes required variables and makes ready for other methods
##### Parameters
##### Returns
##### Examples

### getThemeSettings
Fetch all theme related settings
##### Parameters
##### Returns
##### Examples

### buildTitle
Builds title to be used on each page
##### Parameters
##### Returns
##### Examples

### buildParameters
Builds parameters by merging from all different arrays
##### Parameters
##### Returns
##### Examples

### display
Displays a page
##### Parameters
##### Returns
##### Examples

### displayErrorPage
Displays an error page
##### Parameters
##### Returns
##### Examples

### stretch
Load required php file for page
##### Parameters
##### Returns
##### Examples

### addTemplateParameter
Add a new template parameter
##### Parameters
##### Returns
##### Examples

### getTemplateParameter
Get value of a template parameter
##### Parameters
##### Returns
##### Examples

### collectTemplateParamters
Get all template parameters
##### Parameters
##### Returns
##### Examples

### addAddonParameter
Adds an addon parameter
##### Parameters
##### Returns
##### Examples

### getAddonParameter
Get an addon parameter
##### Parameters
##### Returns
##### Examples

### collectAddonParamters
Fetch all addon parameters
##### Parameters
##### Returns
##### Examples

### initializeCustomFunctions
Intializes custom functions to be access in Twig templates
##### Parameters
##### Returns
##### Examples

### addDirectory
Adds a custom directory to search template files in
##### Parameters
##### Returns
##### Examples
