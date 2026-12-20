### Nameserver01 - NO_RESPONSE

### Nameserver01 - IS_A_RECURSOR

"Nameserver {ns} is a recursor."

(What does this message mean?) An authoritative name server for the domain is
also a recursor

(Why is it important to pay attention to this message?) For security and 
performance reasons best current practice requires to keep the roles of 
authoritative name servers and resolving name servers separate. Having a 
authoritative name server also be a resolver will make it more susceptible 
to amplification and service degradation attacks. There is also an increased 
attack surface for data integrity (cache poisoning) and data privacy (cache 
enumeration). 

(What can I do about it?) You can contact your name server operator about the 
issue.

### Nameserver01 - NO_RECURSOR

### Nameserver02 - NO_RESPONSE

### Nameserver02 - NO_EDNS_SUPPORT

### Nameserver02 - BREAKS_ON_EDNS

### Nameserver02 - EDNS_RESPONSE_WITHOUT_EDNS

### Nameserver02 - EDNS_VERSION_ERROR

### Nameserver02 - NS_ERROR

### Nameserver05 - AAAA_BAD_RDATA

### Nameserver05 - AAAA_QUERY_DROPPED

### Nameserver05 - AAAA_UNEXPECTED_RCODE

### Nameserver05 - AAAA_WELL_PROCESSED

### Nameserver05 - A_UNEXPECTED_RCODE

### Nameserver05 - NO_RESPONSE

### Nameserver10 - N10_NO_RESPONSE_EDNS1_QUERY

### Nameserver10 - N10_UNEXPECTED_RCODE

### Nameserver10 - N10_EDNS_RESPONSE_ERROR

### Nameserver11 - N11_NO_EDNS

### Nameserver11 - N11_NO_RESPONSE

### Nameserver11 - N11_RETURNS_UNKNOWN_OPTION_CODE

### Nameserver11 - N11_UNEXPECTED_ANSWER_SECTION

### Nameserver11 - N11_UNEXPECTED_RCODE

### Nameserver11 - N11_UNSET_AA

### Nameserver12 - NO_RESPONSE

### Nameserver12 - NO_EDNS_SUPPORT

### Nameserver12 - NS_ERROR

### Nameserver12 - Z_FLAGS_NOTCLEAR

### Nameserver13 - NO_RESPONSE

### Nameserver13 - NO_EDNS_SUPPORT

### Nameserver13 - NS_ERROR

### Nameserver13 - MISSING_OPT_IN_TRUNCATED

### Nameserver15 - N15_ERROR_ON_VERSION_QUERY

### Nameserver15 - N15_NO_VERSION_REVEALED

### Nameserver15 - N15_SOFTWARE_VERSION

### Nameserver15 - N15_WRONG_CLASS

