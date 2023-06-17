Apache nifi is a framework to manage data flow between components in a distributed system. An ETL is a typical use case. It enables sytems to recover from conditions like
- Failure of a component
- A component become unstable
- A component becomes overwhelmed

From a system design perspective, it enables
- Evolution of the components independent of each other
- Evolution of the workflow
- Customization of the flow as requirements change

## Getting started

Start the server
> ./bin/nifi.sh run

Ctrl+c to quit

Start the server in background
> ./bin/nifi.sh start

Stop the server
> ./bin/nifi.sh stop

### References
- Overview https://nifi.apache.org/docs/nifi-docs/html/overview.html
- Refer User guide https://nifi.apache.org/docs/nifi-docs/html/user-guide.html
- Refer Developer guide https://nifi.apache.org/developer-guide.html

