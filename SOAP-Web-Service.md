## Quick Start

* use JAX-WS and contract-first approach
* define the required request and response format in the WSDL XSD file.
* use jaxb2 maven plugin to generate the SOAP java classes
* The class annotated by _@Endpoint_ become the web service end point
  * methods annotated @PayloadRoot become the method accepting incoming request
  * attribute _namespace_ used to specify the payload namespace
  * attribute _localPart_ used to specify the payload root element
* use CXF for the contract-last approach
  * demo
  * https://github.com/quantificial/demo-cxf

## Resources

Creating a SOAP Web Service with Spring

https://www.baeldung.com/spring-boot-soap-web-service

Spring Boot SOAP Web Service Example

https://www.concretepage.com/spring-boot/spring-boot-soap-web-service-example

SpringBoot + CXF快速实现SOAP WebService（支持Basic Auth）

https://www.cnblogs.com/lichmama/p/8728262.html
