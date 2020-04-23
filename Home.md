The pages in this Wiki will help you to learn about and use the ISC Animal Schema. It covers the following topics:
1. Background - how this relates to other work
2. Participation - meeting minutes, and how you can participate
3. Creating services using the animal schema
4. Consuming services using the animal schema
5. Understanding the object model

# Background
Historically almost every exchange of data between different IT systems has involved a “translation” from the language and format of one system to another. Usually the burden for this translation was put on the end user. Systems would produce or require a file in a specific format and would leave the user to recode and reformat data - often through an intermediate form such as Microsoft Excel.

This project sought to deliver a common data dictionary, data schema, and a set of extendable standard API definitions that could be used by software developers and vendors to implement modern data exchange that does not require users to export, manipulate, and import files.

# Participation
Over 30 people from 12 Australian companies and organisations volunteered to participate in the initial development of these data schemas. The development work was facilitated by [Rezare Systems](https://rezare.com/) and involved online workshops. Participants were sent links to draft documents prior to the meetings.
You can [[find the meeting minutes here | Meeting Minutes]].

Further contribution and participation is welcomed and encouraged.
* You can review and record [issues](https://github.com/integritysystemscompany/animal_schema/issues) with suggestions for improvement. You will need a [GitHub account](https://github.com/join) to do this.
* If you are have some experience of JSON Schema, you can [create your own Fork](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) of this repository, propose changes and improvements, and submit these for review as a Pull Request.

# Understanding the data model
The data model for the ISC Animal Schema is based on, and extends the [ICAR](https://www.icar.org/) Animal Data Exchange working group data model. That data model can be found at https://github.com/adewg/ICAR. Recommendations from the ISC Animal Schema group are proposed to ICAR and merged into the ICAR model when accepted. Objects and attributes that do not form part of the ICAR Animal Data Exchange model remain as extensions in this repository.

Objects in the ICAR data model (and hence this data model) fall into one of three main classifications:
1. Objects that are intended to be fetched or delivered as **resources** (for instance, with HTTP GET or POST methods).
2. Collections of resources
3. Other types including objects and enumerations

Although JSON Schema does not support inheritance, it does support including objects by use of the "allOf" keyword. ICAR resources (and hence ISC Animal Schema resources) are "inherited" from icarResource.json.
* You can read about the [ICAR resource model](https://github.com/adewg/ICAR/wiki/Working-with-Resources) on the ICAR ADE Wiki.
* You can also learn about the [[ISC Animal Schema extended resources]] and other objects.

# Creating Services using the animal schema
Notes go here

# Consuming Services using the animal schema
Notes go here
