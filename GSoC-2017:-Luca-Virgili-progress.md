[**25/05/2017**] I have created new case for including tables which were not understanded before. I have introduced new types of data structure:
1. Tables that have headers and data cell in the same row. (ex. https://it.wikipedia.org/wiki/I_Griffin#Staff_del_doppiaggio_italiano)
2. Tables where headers have the same structure of data cell (ex. https://it.wikipedia.org/wiki/Isiah_Thomas#Statistiche).

I think that I can stop improving the html parser. Now I will work on creating a general mapping rules.

[**19/05/2017**] In wikipedia pages, we can search for a resource using all accented characters that our keyboard can provide. In my code it's important to delete all these characters, because they can carry us to a lot of errors. So I have added a new function that deletes all accented characters of the resource that the script is analyzing.

[**15/05/2017**] In these days I studied how the `html parser` works and I have tested it on different domains, such as tennis and basket player and tv show. It can't read tables neither like this https://it.wikipedia.org/wiki/I_Griffin#Staff_del_doppiaggio_italiano nor like this https://it.wikipedia.org/wiki/Isiah_Thomas#Statistiche . These tables are particular cases, because the first table has header and associated data in the same row, while the second one has headers that looks like a data row. In the next week, I'll works to fix this.

[**11/05/2017**] I contacted my mentors and we are choosing which idea is better to implement. Meanwhile I'm studying the Simone Papalini's code, for completely understanding how it works.

[**04/05/2017**] My proposal to DBpedia has been accepted. I want to begin to develop my project as soon as possible.