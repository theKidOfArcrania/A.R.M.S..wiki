# Documentation
This page provides some general to specific information of the code impl.

## Package descriptions
Provides general descriptions for various packages
###armsgame.card
This package lays the abstractions and basic implementation code for various card bases. Each of these card bases consists of an internal type and a respective code-name as a sub-type. This internal type is provided to identify each card with a string hierarchy used in extracting proper string-related and data-related resources needed for the card. The sub-type is used in cases where a card has different string-related and data-related resources, but has no difference in functionality; for example, there are different types of ammunitions: multi-target limited ammunitions (where you can attack multiple targets, but ammunition can only be used on limited weapon specs), or single-target rainbow ammunition (where you can only attack one target, but ammunition can be used on any weapon specs), but these essentially have the same functionality. Thus the "code sub-type" becomes essential in not creating repetitive code.

###armsgame.card.res
This package is reserved for image and large data resources.

###armsgame.impl
This package contains the abstract implementations of the project. Essentially, this is anything other than found in the card package.