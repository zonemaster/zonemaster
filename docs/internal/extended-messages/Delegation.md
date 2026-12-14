### Delegation01 - ENOUGH_IPV4_NS_CHILD 	INFO

### Delegation01 - ENOUGH_IPV4_NS_DEL 	INFO

### Delegation01 - ENOUGH_IPV6_NS_CHILD 	INFO

### Delegation01 - ENOUGH_IPV6_NS_DEL 	INFO

### Delegation01 - ENOUGH_NS_CHILD 	INFO

### Delegation01 - ENOUGH_NS_DEL 	INFO

### Delegation01 - NOT_ENOUGH_IPV4_NS_CHILD 	ERROR

### Delegation01 - NOT_ENOUGH_IPV4_NS_DEL 	ERROR

### Delegation01 - NOT_ENOUGH_IPV6_NS_CHILD

"Child does not list enough ({count}) nameservers that resolve to IPv6 "
"addresses. Lower limit set to {minimum}. Name servers: {ns_list}"

(What does this message mean?) A zone should be served from at least two 
separate name servers, to ensure that it is available despite disruptions on 
a host and/or network level. Furthermore, these name servers should be able to 
serve the zone over IPv6 as well as IPv4.

(Why is it important to pay attention to this message?) You should generally 
avoid single points of failure, to mitigate the impact of outages. 

(What can I do about it?) You should contact your registrar and/or name server
operator about the issue.

### Delegation01 - NOT_ENOUGH_IPV6_NS_DEL

"Delegation does not list enough ({count}) nameservers that resolve to IPv6 "
"addresses. Lower limit set to {minimum}. Name servers: {ns_list}"

(What does this message mean?) A zone should be served from at least two 
separate name servers, to ensure that it is available despite disruptions on 
a host and/or network level. Furthermore, these name servers should be able to 
serve the zone over IPv6 as well as IPv4.

(Why is it important to pay attention to this message?) You should generally 
avoid single points of failure, to mitigate the impact of outages. 

(What can I do about it?) You should contact your registrar and/or name server
operator about the issue.

### Delegation01 - NOT_ENOUGH_NS_CHILD 	ERROR

### Delegation01 - NOT_ENOUGH_NS_DEL 	ERROR

### Delegation01 - NO_IPV4_NS_CHILD 	WARNING

### Delegation01 - NO_IPV4_NS_DEL 	WARNING

### Delegation01 - NO_IPV6_NS_CHILD 	WARNING

### Delegation01 - NO_IPV6_NS_DEL 	WARNING

### Delegation02 - DEL_NS_SAME_IP

"IP {ns_ip} in parent refers to multiple nameservers ({nsname_list})."

(What does this message mean?) A zone should be served from at least two 
separate name servers, to ensure that it is available despite disruptions on 
a host and/or network level. Furthermore, these name servers should be able to 
serve the zone over IPv6 as well as IPv4.

(Why is it important to pay attention to this message?) You should generally 
avoid single points of failure, to mitigate the impact of outages. 
Having two or more name servers with separate names but sharing an IP address 
does not satisfy this criteria.

(What can I do about it?) You should contact your registrar and/or name server
operator about the issue.

### Delegation02 - CHILD_NS_SAME_IP

### Delegation02 - DEL_DISTINCT_NS_IP

### Delegation02 - CHILD_DISTINCT_NS_IP

### Delegation03 - REFERRAL_SIZE_TOO_LARGE

### Delegation03 - REFERRAL_SIZE_OK

### Delegation05 - NO_RESPONSE

### Delegation05 - UNEXPECTED_RCODE

### Delegation05 - NS_IS_CNAME

### Delegation05 - NO_NS_CNAME


### Delegation07 - EXTRA_NAME_PARENT

"Parent has nameserver(s) not listed at the child ({extra})."

(What does this message mean?) The parent zone lists a name server 
not in the delegation NS set. 

(Why is it important to pay attention to this message?) This may cause some 
queries to be directed to a name server that is no longer an authoritative for 
the domain, or does not exist (lame delegation). 
The NS sets of delegation and authoritative name server should be in sync. 

(What can I do about it?) You should contact your registrar and/or name server
operator about the issue.

