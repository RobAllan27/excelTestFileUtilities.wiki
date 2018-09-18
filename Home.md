Welcome to the excelTestFileUtilities wiki!

# DATC
The DATC test tool takes textual description of a web page, that could be produced by BAs. This is then annotated with details of where in the excel sheet specific values and requirements exist - on the blue section. The macros that are embedded are then able to create output test cases. The advatnage of this process is BAs simply provide a laid out set of requirements for what should be displayed.
There is then a straight forward 'low' complexity task to translate this into annotated values - it may be that BAs are asked to do this.


The next step of this approach is to structured data that can be fed into Selenium to similarly test automation frameworks, to go to pages and search for the relevant entity - this could be extended in future to check for style sheets etc.

# DRASTIC
This is replay of static review tool that would index across multiple excel sheets and then produce results of where there were inconsistencies between the various requirements and design documents - inevitably influenced by the source domain, but the macro shows iterations through multiple pages and layers of requirements.