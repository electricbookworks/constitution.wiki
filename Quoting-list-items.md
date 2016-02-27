Some annexures contains quoted passages. The original quotation uses quote marks. We are going to use blockquotes, which are more sematically correct and can be better controlled with styling.

The quoted passages include list numbering that starts at, say, '2'. In HTML, by default an ordered list will always start at 1. But here we need to start the list at 2.

To do that, we have to add the attribute `start='2'` to the list.

In Annexure A, that looks like this, at section 2:

~~~
2.	The replacement of item 2 with the following item:

	> 2. The seats in the National Assembly as determined in terms of section 46 of the new Constitution, shall be filled as follows:
	> 	1.	One half of the seats from regional lists submitted by the respective parties, with a fixed number of seats reserved for each region as determined by the Commission for the next election of the Assembly, taking into account available scientifically based data in respect of voters, and representations by interested parties.
	> 	1.	The other half of the seats from national lists submitted by the respective parties, or from regional lists where national lists were not submitted.”.
	> {:start='2'}
~~~

Note that the indentation of the `{:start='2'}` tag must:

1. match the indentation of the list item you want to affect; in this case, the `2. The seats`…; and
2. be placed after any sub items in the list.

To see what that looks like output, paste that markdown into [kramdown.herokuapp.com](http://kramdown.herokuapp.com/). Also add this CSS to Settings > Custom styles:

~~~
ol li {
  list-style-type: decimal; }

ol li li {
  list-style-type: lower-alpha; }

ol li li li {
  list-style-type: lower-roman; }

ol li blockquote li {
  list-style-type: decimal; }

ol li blockquote li li {
  list-style-type: lower-alpha; }

ol li blockquote li li li {
  list-style-type: lower-roman; }
~~~