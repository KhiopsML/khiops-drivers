# CI - Notes about using Git in Linux containers

When Git is not installed in a Linux container, GitHub's checkout action fallbacks to using the Git REST API.
However, this Git REST API is limited and thus does not support some features of Git such as submodules.
So, we have to install Git in order to use these features.