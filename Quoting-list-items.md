Annexure A contains quoted passages. The quoted passages include list numbering that starts at, say, '16'. In markdown, we cannot start a list at anything other than '1', so in these quotations we can't use automatic list numbering. We must use manual text for the quoted list numbers.

The [kramdown spec](http://kramdown.gettalong.org/syntax.html#ordered-and-unordered-lists) describes what we must do:

> If you want to start a paragraph with something that looks like a list item marker, you need to escape it. This is done by escaping the period in an ordered list or the list item marker in an unordered list:
>
> ~~~
> 1984\. It was great
> \- others say that, too!
> ~~~

In our case in Annexure A, that looks like this, at section 9:

~~~
9.	The replacement of item 16 with the following item:

	“Designation of representatives

	16\. (1) After the counting of votes has been concluded, the number of representatives of each party has been determined and the election result has been declared in terms of section 190 of the new Constitution, the Commission shall, within two days after such declaration, designate from each list of candidates, published in terms of national legislation, the representatives of each party in the legislature.\\
	(2) Following the designation in terms of subitem (1), if a candidate’s name appears on more than one list for the National Assembly or on lists for both the National Assembly and a provincial legislature (if an election of the Assembly and a provincial legislature is held at the same time), and such candidate is due for designation as a representative in more than one case, the party which submitted such lists shall, within two days after the said declaration, indicate to the Commission from which list such candidate will be designated or in which legislature the candidate will serve, as the case may be, in which event the candidate’s name shall be deleted from the other lists.\\
	(3) The Commission shall forthwith publish the list of names of representatives in the legislature or legislatures.”..
~~~

Note the `\\` manual line breaks at the end of the quoted list items.
