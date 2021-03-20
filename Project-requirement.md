> We are free to choose the design and implementation details of the project.\
> We are free to design how other parts of seller's system will consume this project.

The seller(our organisation) assigned us(software developers) to develop something to communicating with manufacturer's warranty service, so that our transactions can include warranties. The seller already has projects that handle all other aspects of the transaction.

**This project is responsible for communicating with manufacturer's warranty service and keeping the records, in the process of completing a transaction.**

We decided to build an ASP.NET Core Web API project, that has its own process and its own data storage. It exposed http endpoints for other parts of seller's system to make requests.

It is developed as a micro-service
* because the functionality is fairly independent from other parts of sellers system
* it can be developed, deployed and updated somewhat separately

### Single order, single product

Note that manufacturer's warranty service allows multiple orders in a warranty case, and multiple products in each order.\
However, our organisation only does transaction with one order and one product, and we only need to support that.