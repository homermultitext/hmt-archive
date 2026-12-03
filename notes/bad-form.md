* What they say: urn:cite2:hmt:datamodels.v1: is "not documented in citecollections", and its properties urn, label and description are not in citeproperties.
* Cause: the one #!citedata block in header/0.library+datamoddels.cex lists the data models. Its header declares only the collection urn:cite2:cite:datamodels.v1:. But two of its rows, codexmodel and paragraphing, are in the hmt namespace (urn:cite2:hmt:datamodels.v1:…), which is a collection nobody declares.
* The real release: it has exactly the same structure and gives the same two warnings, so this is harmless.
* To remove them: either declare the hmt collection (one line in #!citecollections, three in #!citeproperties) and move those two rows to their own #!citedata block, or leave it as the real release does.

