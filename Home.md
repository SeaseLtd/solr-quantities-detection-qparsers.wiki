# Solr Quantities detection qparsers collection
Welcome, Solr explorer!   
This is a repository containing a set of Solr add-ons for detecting and managing quantities within query strings.

The concept around a quantity has been nicely described here [1] and here [2], by Martin Fowler.     
Shortly, a dimensioned quantity can be seen as a pair of an amount and a unit (such as "thirty meters" or "two kilograms", or 267 dollars - yes, a money is a case of dimensioned quantity)     

TODO: quantity class representation

Sometimes, quantities have a special meaning within an application context, especially in a search application like e-commerce shops where products are identified by dimensions 

![Quantity (Martin Fowler)](http://www.dsc.ufcg.edu.br/~jacques/cursos/map/recursos/fowler-ap/Analysis%20Pattern%20Quantity_files/quantityClass.gif)

Let's take a random example from the above list: a shop selling beer.   
As you can imagine, beer is offered in several containers (e.g. cans, bottles); each of them is available in several sizes (e.g. 25cl, 50cl, 75cl).      

A good catalog would capture these information in dedicated fields, like "container" (bottle, can) and "capacity" (25cl, 50cl, 75cl in the example above) so the search logic can properly use them for faceting and narrowing.  

***

[1] https://martinfowler.com/books/ap.html    
[2] http://www.dsc.ufcg.edu.br/~jacques/cursos/map/recursos/fowler-ap/Analysis%20Pattern%20Quantity.htm