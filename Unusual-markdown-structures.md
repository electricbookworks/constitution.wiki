Sometimes, to create a particular effect in HTML, we have to know some uncommon markdown tricks.

## Empty list items

In this list from Schedule 6, one of the parent list items contains no text:

~~~
1.	To the extent that it is necessary for an assignment of legislation under subitem (1) to be effectively carried out, the President, by proclamation, may—
	1.	amend or adapt the legislation to regulate its interpretation or application;
	1.	where the assignment does not apply to the whole of any piece of legislation, repeal and re-enact, with or without any amendments or adaptations referred to in paragraph (a), those provisions to which the assignment applies or to the extent that the assignment applies to them; or
	1.	regulate any other matter necessary as a result of the assignment, including the transfer or secondment of staff, or the transfer of assets, liabilities, rights and obligations, to or from the national or a provincial executive or any department of state, administration, security service or other institution.
1.	
	1.	A copy of each proclamation issued in terms of subitem (1) or (2) must be submitted to the National Assembly and the National Council of Provinces within 10 days of the publication of the proclamation.
	1.	If both the National Assembly and the National Council by resolution disapprove the proclamation or any provision of it, the proclamation or provision lapses, but without affecting—
~~~

This is what we want:

> 1.	To the extent that it is necessary for an assignment of legislation under subitem (1) to be effectively carried out, the President, by proclamation, may—
> 	1.	amend or adapt the legislation to regulate its interpretation or application;
> 	1.	where the assignment does not apply to the whole of any piece of legislation, repeal and re-enact, with or without any amendments or adaptations referred to in paragraph (a), those provisions to which the assignment applies or to the extent that the assignment applies to them; or
> 	1.	regulate any other matter necessary as a result of the assignment, including the transfer or secondment of staff, or the transfer of assets, liabilities, rights and obligations, to or from the national or a provincial executive or any department of state, administration, security service or other institution.
> 1.	
> 	1.	A copy of each proclamation issued in terms of subitem (1) or (2) must be submitted to the National Assembly and the National Council of Provinces within 10 days of the publication of the proclamation.
> 	1.	If both the National Assembly and the National Council by resolution disapprove the proclamation or any provision of it, the proclamation or provision lapses, but without affecting—

For this to work, the empty list item must contain *something*, even just a tab character after the `1.` in order for the list item to appear. Otherwise kramdown will treat the `1.` as text on the end of the previous list item sentence.
