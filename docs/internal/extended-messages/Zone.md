### Zone01 - Z01_MNAME_HAS_LOCALHOST_ADDR

### Zone01 - Z01_MNAME_IS_DOT

### Zone01 - Z01_MNAME_IS_LOCALHOST

### Zone01 - Z01_MNAME_IS_MASTER

### Zone01 - Z01_MNAME_MISSING_SOA_RECORD

### Zone01 - Z01_MNAME_NO_RESPONSE

### Zone01 - Z01_MNAME_NOT_AUTHORITATIVE

### Zone01 - Z01_MNAME_NOT_IN_NS_LIST

### Zone01 - Z01_MNAME_NOT_MASTER

### Zone01 - Z01_MNAME_NOT_RESOLVE

### Zone01 - Z01_MNAME_UNEXPECTED_RCODE

### Zone05 - EXPIRE_MINIMUM_VALUE_LOWER

"SOA 'expire' value ({expire}) is less than the recommended one " "({required_expire})."

(What does this message mean?) The DNS SOA (Start of Authority) expire value 
determines how long a secondary DNS server for a zone can continue serving 
its copy of the zone if it is unable to contact the primary server. 

(Why is it important to pay attention to this message?)
The value should be large enough to cover the time it would take to restore  
functionality to the primary server in a worst case scenario. 
Current recommendation is 2–4 weeks. 

(What can I do about it?) You can contact your name server operator about 
SOA configurations. 


### Zone09 - Z09_ARPA_EMAIL_DOMAIN

### Zone09 - Z09_INCONSISTENT_MX

### Zone09 - Z09_INCONSISTENT_MX_DATA

### Zone09 - Z09_MISSING_MAIL_EXCHANGE

### Zone09 - Z09_MX_DATA

### Zone09 - Z09_MX_FOUND

### Zone09 - Z09_NON_AUTH_MX_RESPONSE

### Zone09 - Z09_NO_MX_FOUND

### Zone09 - Z09_NO_MX_FOUND_OR_EXPECTED

### Zone09 - Z09_NO_RESPONSE_MX_QUERY

### Zone09 - Z09_NO_SERVERS_MX_RESPONSE

### Zone09 - Z09_NULL_MX_NON_ZERO_PREF

### Zone09 - Z09_NULL_MX_WITH_OTHER_MX

### Zone09 - Z09_ROOT_EMAIL_DOMAIN

### Zone09 - Z09_TLD_EMAIL_DOMAIN

### Zone09 - Z09_UNEXPECTED_RCODE_MX

### Zone09 - Z09_VALID_NULL_MX

### Zone10 - MULTIPLE_SOA

### Zone10 - NO_RESPONSE

### Zone10 - NO_SOA_IN_RESPONSE

### Zone10 - ONE_SOA

### Zone10 - WRONG_SOA

### Zone11 - Z11_DIFFERENT_SPF_POLICIES_FOUND

### Zone11 - Z11_INCONSISTENT_SPF_POLICIES

### Zone11 - Z11_NO_SPF_FOUND

### Zone11 - Z11_NO_SPF_NON_MAIL_DOMAIN

### Zone11 - Z11_NON_NULL_SPF_NON_MAIL_DOMAIN

### Zone11 - Z11_NULL_SPF_NON_MAIL_DOMAIN

### Zone11 - Z11_SPF_MULTIPLE_RECORDS

### Zone11 - Z11_SPF_SYNTAX_ERROR

### Zone11 - Z11_SPF_SYNTAX_OK

### Zone11 - Z11_UNABLE_TO_CHECK_FOR_SPF


