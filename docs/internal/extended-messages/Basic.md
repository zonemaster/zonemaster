### Basic01 - B01_CHILD_FOUND

### Basic01 - B01_CHILD_IS_ALIAS

### Basic01 - B01_INCONSISTENT_ALIAS

### Basic01 - B01_INCONSISTENT_DELEGATION

### Basic01 - B01_NO_CHILD

### Basic01 - B01_PARENT_DISREGARDED

### Basic01 - B01_PARENT_FOUND

### Basic01 - B01_PARENT_NOT_FOUND

### Basic01 - B01_PARENT_UNDETERMINED

### Basic01 - B01_ROOT_HAS_NO_PARENT

### Basic01 - B01_SERVER_ZONE_ERROR

### Basic02 - B02_AUTH_RESPONSE_SOA

### Basic02 - B02_NO_DELEGATION

"There is no delegation (name servers) for \"{domain}\" which means it does "
"not exist as a zone."

(What does this message mean?) The tested domain name is not active in any
sense on the Internet. Most of the time, this can be due to one of the
following: a typing error in the domain name, the domain name does not exist
or is suspended, or none of the name servers which are authoritative for the
zone are working. 

(Why is it important to pay attention to this message?) If the domain name is
used for anything (mail, web or other services) those services are not working.

(What can I do about it?) In most cases you should contact your registrar to
find out the status of the domain name. It might be that it has been 
deactivated or removed due to non-payment or other issues. If the domain name 
is directly below a top-level domain (such as .com) or a public suffix (such as
.co.uk), then the registrar can often help with this issue.

### Basic02 - B02_NO_WORKING_NS

"There is no working name server for \"{domain}\" so it is unreachable."

(What does this message mean?) The name servers are needed for the domain
name to be working, and none of the name servers are correctly serving the
domain name. The result is the same as if the domain name is removed.

(Why is it important to pay attention to this message?) If the domain name is
used for anything (mail, web or other services) those services are not working.

(What can I do about it?) Contact the DNS operator for the domain name. If the
If the domain name is directly below a top-level domain (such as .com) or a 
public suffix (such as .co.uk), then the registrar can often help with this 
issue.


### Basic02 - B02_NS_BROKEN

### Basic02 - B02_NS_NOT_AUTH

### Basic02 - B02_NS_NO_IP_ADDR

### Basic02 - B02_NS_NO_RESPONSE

### Basic02 - B02_UNEXPECTED_RCODE

"Name server \"{ns}\" responds with an unexpected RCODE name (\"{rcode}\") on "
"an SOA query."

(What does this message mean?) The name servers are needed for the domain
name to be working, and the given name server does not respond correctly to
queries.

(Why is it important to pay attention to this message?) For a domain name to 
work properly, it is important to have two or more working name servers. That 
way, they provide redundancy in case one of them is not working.

(What can I do about it?) Contact the DNS operator for the domain name. If the
domain name is directly under a top-level domain, then the registrar can often
help with this issue.






