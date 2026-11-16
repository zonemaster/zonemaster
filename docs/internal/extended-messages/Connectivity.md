### Connectivity01 - CN01_IPV4_DISABLED

### Connectivity01 - CN01_IPV6_DISABLED

### Connectivity01 - CN01_MISSING_NS_RECORD_UDP

### Connectivity01 - CN01_MISSING_SOA_RECORD_UDP

### Connectivity01 - CN01_NO_RESPONSE_NS_QUERY_UDP

### Connectivity01 - CN01_NO_RESPONSE_SOA_QUERY_UDP

### Connectivity01 - CN01_NO_RESPONSE_UDP

### Connectivity01 - CN01_NS_RECORD_NOT_AA_UDP

### Connectivity01 - CN01_SOA_RECORD_NOT_AA_UDP

### Connectivity01 - CN01_UNEXPECTED_RCODE_NS_QUERY_UDP

### Connectivity01 - CN01_UNEXPECTED_RCODE_SOA_QUERY_UDP

### Connectivity01 - CN01_WRONG_NS_RECORD_UDP

### Connectivity01 - CN01_WRONG_SOA_RECORD_UDP

### Connectivity02 - CN02_MISSING_NS_RECORD_TCP

### Connectivity02 - CN02_MISSING_SOA_RECORD_TCP

### Connectivity02 - CN02_NO_RESPONSE_NS_QUERY_TCP

(What does this message mean?) All name servers are expected to be able to
communicate over two protocols, UDP and TCP. Both are needed for robust
operation. In this case one of the name servers for the domain name does not
support TCP.

(Why is it important to pay attention to this message?) If the name server is 
unavailable over TCP, it may in some cases affect its ability to answer 
queries. All name servers should therefore be reachable both over TCP and UDP. 

(What can I do about it?) You can contact your name server operator about the issue.

### Connectivity02 - CN02_NO_RESPONSE_SOA_QUERY_TCP

### Connectivity02 - CN02_NO_RESPONSE_TCP

"Nameserver {ns} does not respond to any queries over TCP."

(What does this message mean?) All name servers are expected to be able to
communicate over two protocols, UDP and TCP. Both are needed for robust
operation. In this case one of the name servers for the domain name does not
support TCP.

(Why is it important to pay attention to this message?) Failure to communicate
over TCP can cause some DNS queries for certain names and certain types to fail,
especially if the response is large. This, in turn, degrades the operation of the
domain name in ways that can be hard to troubleshoot.

(What can I do about it?) Contact the DNS operator for the domain name. If the
domain name is directly under a top-level domain, public suffix (such as .co.uk)
then the registrar can often help with this issue.

### Connectivity02 - CN02_NS_RECORD_NOT_AA_TCP

### Connectivity02 - CN02_SOA_RECORD_NOT_AA_TCP

### Connectivity02 - CN02_UNEXPECTED_RCODE_NS_QUERY_TCP

### Connectivity02 - CN02_UNEXPECTED_RCODE_SOA_QUERY_TCP

### Connectivity02 - CN02_WRONG_NS_RECORD_TCP

### Connectivity02 - CN02_WRONG_SOA_RECORD_TCP

### Connectivity03 - EMPTY_ASN_SET

### Connectivity03 - ERROR_ASN_DATABASE

### Connectivity03 - IPV4_ONE_ASN

### Connectivity03 - IPV4_SAME_ASN

### Connectivity03 - IPV4_DIFFERENT_ASN

### Connectivity03 - IPV6_ONE_ASN

### Connectivity03 - IPV6_SAME_ASN

### Connectivity03 - IPV6_DIFFERENT_ASN

### Connectivity03 - CN04_EMPTY_PREFIX_SET

### Connectivity03 - CN04_ERROR_PREFIX_DATABASE

### Connectivity03 - CN04_IPV4_DIFFERENT_PREFIX

### Connectivity03 - CN04_IPV4_SAME_PREFIX

### Connectivity03 - CN04_IPV4_SINGLE_PREFIX

### Connectivity03 - CN04_IPV6_DIFFERENT_PREFIX

### Connectivity03 - CN04_IPV6_SAME_PREFIX

### Connectivity03 - CN04_IPV6_SINGLE_PREFIX

### Connectivity04 - CN04_EMPTY_PREFIX_SET

### Connectivity04 - CN04_ERROR_PREFIX_DATABASE

### Connectivity04 - CN04_IPV4_DIFFERENT_PREFIX

### Connectivity04 - CN04_IPV4_SAME_PREFIX

### Connectivity04 - CN04_IPV4_SINGLE_PREFIX

### Connectivity04 - CN04_IPV6_DIFFERENT_PREFIX

### Connectivity04 - CN04_IPV6_SAME_PREFIX

### Connectivity04 - CN04_IPV6_SINGLE_PREFIX


