## Resubmission

This is a resubmission. In this version I have:

* Written all software and package names in single quotes in the Title
  and Description, with correct case ('beamer').
* Removed direct console output: plot_components() now returns an object
  of class "gganimslide_components" with a print() method. The former
  print(doc, target = file) in ggppt() only wrote the .pptx file via
  officer's print method (no console output); it now calls that method
  explicitly.

## R CMD check results

0 errors | 0 warnings | 1 note

* This is a new release.