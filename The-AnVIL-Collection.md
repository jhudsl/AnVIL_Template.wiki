## Adding the AnVIL Collection to your course

The AnVIL Collection is an auto-generating library of AnVIL related courses. The functionality is already built into this template. It is rendered from on `Index.Rmd` using the following markdown and R code:

```
## AnVIL Collection {-}

Please check out our full collection of AnVIL and related resources below!

```{r, echo = FALSE, message = FALSE, warning = FALSE}
source("scripts/anvil_repo_table.R")

# Add below any repositories that should not be added
exclude = c(
  "anvil-intro",
  "AnVIL_Template",
  "AnVIL_Template_Test",
  "GDSCN_bookdown_style"
)
# Create table for AnVIL repos detected through the API
knitr::kable(make_anvil_repo_table(exclude), format = "html")
```
- the `source()` function pulls in a customized script that builds the library.
- the `exclude` object is a vector that is used to filter out any AnVIL related repositories that you don't want to appear in the Collection printed in your course. For example, we don't want to link to the `AnVIL_Template` because it isn't a course.
- `make_anvil_repo_table(exclude)` creates the table used on your course's site.

You can remove this Collection from your course if you wish.

## Adding your course to the AnVIL Collection

The Collection workflow uses three important things to add your course to the AnVIL Collection. These are the repository **description**, **homepage**, and **topics** tags. 

Start by clicking the gear button on the top right of the repository page on GitHub next to "About".

![Where is the `gear` button next to the "About" menu?](https://raw.githubusercontent.com/jhudsl/AnVIL_Template/main/resources/screenshots/repo-about.png)

### Repository Description

Enter a concise description, for example "A guide for instructors using AnVIL for workshops, lessons, or courses."

![Add a description to the repository.](https://raw.githubusercontent.com/jhudsl/AnVIL_Template/main/resources/screenshots/repo-description.png)

### Repository Homepage

Make sure you link to the website where your course is being rendered. For example, this repository links to https://jhudatascience.org/AnVIL_Book_Instructor_Guide.

![Add a homepage link to the repository.](https://raw.githubusercontent.com/jhudsl/AnVIL_Template/main/resources/screenshots/repo-homepage.png)

### Repository Topics

Finally, you'll want to tag your repository with the `anvil` topic. You should also add any other relevant topics here, as they will be listed in the Collection table!

![Add topics tags to the repository.](https://raw.githubusercontent.com/jhudsl/AnVIL_Template/main/resources/screenshots/repo-tags.png)
