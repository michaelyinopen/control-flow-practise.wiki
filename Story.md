This project features an imaginary story of machine's warranty. In a machine transaction, a warranty is purchased together with the machine. The buyer buys the machine and the warranty from the seller, but the warranty is issued by the manufacturer directly.

To make this transaction, the seller has to ask for the price of the warranty before. The seller also has to provide the transaction information to the manufaturer for calculating the price, and for record keeping.

This project is how the seller communicates with the manufacturer about warranty information.
* The manufacturer provides a service that the seller can make http requests. [[Manufacturer warranty service specification]]
* The seller has projects that handle all other aspects of the transaction. This project exposes http request endpoints that those services can call. [[Todo add link to the specification of how to use this project]]