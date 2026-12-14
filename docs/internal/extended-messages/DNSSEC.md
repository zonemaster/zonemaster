### DNSSEC01 - DS01_DS_ALGO_2_MISSING

### DNSSEC01 - DS01_DS_ALGO_DEPRECATED

### DNSSEC01 - DS01_DS_ALGO_NOT_DS

### DNSSEC01 - DS01_DS_ALGO_OK

### DNSSEC01 - DS01_DS_ALGO_PRIVATE

### DNSSEC01 - DS01_DS_ALGO_RESERVED

### DNSSEC01 - DS01_DS_ALGO_UNASSIGNED

### DNSSEC01 - DS01_NO_RESPONSE

### DNSSEC01 - DS01_PARENT_SERVER_NO_DS

### DNSSEC01 - DS01_PARENT_ZONE_NO_DS

### DNSSEC01 - DS01_ROOT_N_NO_UNDEL_DS

### DNSSEC01 - DS01_UNDEL_N_NO_UNDEL_DS

### DNSSEC02 - DS02_ALGO_NOT_SUPPORTED_BY_ZM

### DNSSEC02 - DS02_DNSKEY_NOT_FOR_ZONE_SIGNING

### DNSSEC02 - DS02_DNSKEY_NOT_SEP

### DNSSEC02 - DS02_DNSKEY_NOT_SIGNED_BY_ANY_DS

### DNSSEC02 - DS02_NO_DNSKEY_FOR_DS

### DNSSEC02 - DS02_NO_MATCHING_DNSKEY_RRSIG

### DNSSEC02 - DS02_NO_MATCH_DS_DNSKEY

### DNSSEC02 - DS02_NO_VALID_DNSKEY_FOR_ANY_DS

### DNSSEC02 - DS02_RRSIG_NOT_VALID_BY_DNSKEY

### DNSSEC03 - DS03_ERROR_RESPONSE_NSEC_QUERY

### DNSSEC03 - DS03_ERR_MULT_NSEC3

### DNSSEC03 - DS03_ILLEGAL_HASH_ALGO

### DNSSEC03 - DS03_ILLEGAL_ITERATION_VALUE

"The following servers respond with the NSEC3 iteration value {int}. The "
"recommended practice is to set this value to 0. Fetched from name servers "
"\"{ns_list}\"."

(What does this message mean?) The iteration value determines how many times 
the name for NSEC3 record should be run through the hashing algorithm. 

(Why is it important to pay attention to this message?) The first iteration 
typically provides a good enough protection. Repeated hashing increases the 
load on resolvers while offering next to no benefit.The use of values other 
than 0 has been deprecated.

(What can I do about it?) You can contact your name server operator about the 
issue.

### DNSSEC03 - DS03_ILLEGAL_SALT_LENGTH

"The following servers respond with a non-empty salt in NSEC3 ({int} octets). "
"The recommended practice is to use an empty salt. Fetched from name servers "
"\"{ns_list}\"."

(What does this message mean?) Salt is random data used by hashing algorithms 
to increase protection against attacks using pre-computed data.

(Why is it important to pay attention to this message?) DNS-data by its nature 
already has a random element to it considered sufficient to render additional 
salt unnecessary, meaning the salt contributes noise rather than protection.

(What can I do about it?) Contact your namer server operator about this issue.

### DNSSEC03 - DS03_INCONSISTENT_HASH_ALGO

### DNSSEC03 - DS03_INCONSISTENT_ITERATION

### DNSSEC03 - DS03_INCONSISTENT_NSEC3_FLAGS

### DNSSEC03 - DS03_INCONSISTENT_SALT_LENGTH

### DNSSEC03 - DS03_LEGAL_EMPTY_SALT

### DNSSEC03 - DS03_LEGAL_HASH_ALGO

### DNSSEC03 - DS03_LEGAL_ITERATION_VALUE

### DNSSEC03 - DS03_NO_DNSSEC_SUPPORT

### DNSSEC03 - DS03_NO_NSEC3

### DNSSEC03 - DS03_NO_RESPONSE_NSEC_QUERY

### DNSSEC03 - DS03_NSEC3_OPT_OUT_DISABLED

### DNSSEC03 - DS03_NSEC3_OPT_OUT_ENABLED_NON_TLD

### DNSSEC03 - DS03_NSEC3_OPT_OUT_ENABLED_TLD

### DNSSEC03 - DS03_SERVER_NO_DNSSEC_SUPPORT

### DNSSEC03 - DS03_SERVER_NO_NSEC3

### DNSSEC03 - DS03_UNASSIGNED_FLAG_USED

### DNSSEC05 - DS05_ALGO_RECOMMENDED 	

### DNSSEC05 - DS05_ALGO_MAY 	

### DNSSEC05 - DS05_ALGO_NOT_RECOMMENDED 	

### DNSSEC05 - DS05_ALGO_NOT_ZONE_SIGN 	

### DNSSEC05 - DS05_ALGO_DEPRECATED 	

### DNSSEC05 - DS05_ALGO_RESERVED

### DNSSEC05 - DS05_ALGO_UNASSIGNED

### DNSSEC05 - DS05_ALGO_PRIVATE 	

### DNSSEC07 - DS07_DS_FOR_SIGNED_ZONE

### DNSSEC07 - DS07_DS_ON_PARENT_SERVER

### DNSSEC07 - DS07_INCONSISTENT_DS

### DNSSEC07 - DS07_INCONSISTENT_SIGNED

### DNSSEC07 - DS07_NON_AUTH_RESPONSE_DNSKEY

### DNSSEC07 - DS07_NOT_SIGNED

"The zone is not signed."

(What does this message mean?) Zones can be signed (DNSSEC) to protect users 
against manipulated translation to rogue internet addresses. This zone is not.

(Why is it important to pay attention to this message?) An attacker could 
secretly manipulate the IP address and divert e-mails addressed to you to their
own mail server. 

(What can I do about it?) You can contact your name server operator and/or your 
registrar about enabling DNSSEC.


### DNSSEC07 - DS07_NOT_SIGNED_ON_SERVER

"The following name servers respond with no DNSKEY (unsigned child zone). "
"Name servers: \"{ns_list}\"."

(What does this message mean?) A signed zone requires that the authoritative 
name servers have a DNSKEY rrset published. This key is used to verify the 
signatures for all other rrsets. At least one server is missing this rrset.

(Why is it important to pay attention to this message?) All authoritative 
name servers for the domain need to have the same DNSKEY rrset published. 
If one or more name servers publishes different keys, or no keys at all, 
it may cause problems resolving the domain. 

(What can I do about it?) Contact your name server operator about the issue.


### DNSSEC07 - DS07_NO_DS_ON_PARENT_SERVER

"The following parent name servers respond without DS record for the child "
"zone. Name servers: \"{ns_list}\"."

(What does this message mean?) DS (Delegation Signer) is a resource record in 
the parent zone of the domain. It contains a hash of the DNSKEY (KSK/CSK) used 
as secure entry point for the domain, which is a part of the chain of trust. 

(Why is it important to pay attention to this message?) If one or more name 
servers for the parent zone does not have a valid DS published, it may cause 
problems resolving the domain. 

(What can I do about it?) Contact your registrar and/or name server operator 
about the issue.


### DNSSEC07 - DS07_NO_DS_FOR_SIGNED_ZONE

"The parent zone has no DS record for the signed child zone."

(What does this message mean?) DS (Delegation Signer) is a resource record in 
the parent zone of the domain. It contains a hash of the DNSKEY (KSK/CSK) used 
as secure entry point for the domain, which is a part of the chain of trust. 

(Why is it important to pay attention to this message?) To get the protection 
DNSSEC offers, a correct DS record has to be published in the parent zone. 

(What can I do about it?) You can contact your name server operator and/or your
registrar about publishing a DS record.

### DNSSEC07 - DS07_NO_RESPONSE_DNSKEY

### DNSSEC07 - DS07_SIGNED

### DNSSEC07 - DS07_SIGNED_ON_SERVER

### DNSSEC07 - DS07_UNEXP_RCODE_RESP_DNSKEY

### DNSSEC08 - DS08_ALGO_NOT_SUPPORTED_BY_ZM

### DNSSEC08 - DS08_DNSKEY_RRSIG_EXPIRED

### DNSSEC08 - DS08_DNSKEY_RRSIG_NOT_YET_VALID

### DNSSEC08 - DS08_MISSING_RRSIG_IN_RESPONSE

### DNSSEC08 - DS08_NO_MATCHING_DNSKEY

### DNSSEC08 - DS08_RRSIG_NOT_VALID_BY_DNSKEY

### DNSSEC09 - DS09_ALGO_NOT_SUPPORTED_BY_ZM

### DNSSEC09 - DS09_MISSING_RRSIG_IN_RESPONSE

### DNSSEC09 - DS09_NO_MATCHING_DNSKEY

### DNSSEC09 - DS09_RRSIG_NOT_VALID_BY_DNSKEY

### DNSSEC09 - DS09_SOA_RRSIG_EXPIRED

### DNSSEC09 - DS09_SOA_RRSIG_NOT_YET_VALID

### DNSSEC10 - DS10_ALGO_NOT_SUPPORTED_BY_ZM

### DNSSEC10 - DS10_ERR_MULT_NSEC

### DNSSEC10 - DS10_ERR_MULT_NSEC3

### DNSSEC10 - DS10_EXPECTED_NSEC_NSEC3_MISSING

### DNSSEC10 - DS10_HAS_NSEC

### DNSSEC10 - DS10_HAS_NSEC3

### DNSSEC10 - DS10_INCONSISTENT_NSEC

### DNSSEC10 - DS10_INCONSISTENT_NSEC3

### DNSSEC10 - DS10_INCONSISTENT_NSEC_NSEC3

### DNSSEC10 - DS10_MIXED_NSEC_NSEC3

### DNSSEC10 - DS10_NSEC3PARAM_GIVES_ERR_ANSWER

### DNSSEC10 - DS10_NSEC3PARAM_MISMATCHES_APEX

### DNSSEC10 - DS10_NSEC3PARAM_QUERY_RESPONSE_ERR

### DNSSEC10 - DS10_NSEC3_ERR_TYPE_LIST

### DNSSEC10 - DS10_NSEC3_MISMATCHES_APEX

### DNSSEC10 - DS10_NSEC3_MISSING_SIGNATURE

### DNSSEC10 - DS10_NSEC3_NODATA_MISSING_SOA

### DNSSEC10 - DS10_NSEC3_NODATA_WRONG_SOA

### DNSSEC10 - DS10_NSEC3_NO_VERIFIED_SIGNATURE

### DNSSEC10 - DS10_NSEC3_RRSIG_EXPIRED

### DNSSEC10 - DS10_NSEC3_RRSIG_NOT_YET_VALID

### DNSSEC10 - DS10_NSEC3_RRSIG_NO_DNSKEY

### DNSSEC10 - DS10_NSEC3_RRSIG_VERIFY_ERROR

### DNSSEC10 - DS10_NSEC_ERR_TYPE_LIST

### DNSSEC10 - DS10_NSEC_GIVES_ERR_ANSWER

### DNSSEC10 - DS10_NSEC_MISMATCHES_APEX

### DNSSEC10 - DS10_NSEC_MISSING_SIGNATURE

### DNSSEC10 - DS10_NSEC_NODATA_MISSING_SOA

### DNSSEC10 - DS10_NSEC_NODATA_WRONG_SOA

### DNSSEC10 - DS10_NSEC_NO_VERIFIED_SIGNATURE

### DNSSEC10 - DS10_NSEC_QUERY_RESPONSE_ERR

### DNSSEC10 - DS10_NSEC_RRSIG_EXPIRED

### DNSSEC10 - DS10_NSEC_RRSIG_NOT_YET_VALID

### DNSSEC10 - DS10_NSEC_RRSIG_NO_DNSKEY

### DNSSEC10 - DS10_NSEC_RRSIG_VERIFY_ERROR

### DNSSEC10 - DS10_NONSTANDARD_NSEC_RESPONSE

### DNSSEC10 - DS10_SERVER_NO_DNSSEC

### DNSSEC10 - DS10_ZONE_NO_DNSSEC

### DNSSEC11 - DS11_INCONSISTENT_DS

### DNSSEC11 - DS11_INCONSISTENT_SIGNED_ZONE

### DNSSEC11 - DS11_UNDETERMINED_DS

### DNSSEC11 - DS11_UNDETERMINED_SIGNED_ZONE

### DNSSEC11 - DS11_PARENT_WITHOUT_DS

### DNSSEC11 - DS11_PARENT_WITH_DS

### DNSSEC11 - DS11_NS_WITH_SIGNED_ZONE

### DNSSEC11 - DS11_NS_WITH_UNSIGNED_ZONE

### DNSSEC11 - DS11_DS_BUT_UNSIGNED_ZONE


### DNSSEC13 - DS13_ALGO_NOT_SIGNED_DNSKEY

### DNSSEC13 - DS13_ALGO_NOT_SIGNED_NS

### DNSSEC13 - DS13_ALGO_NOT_SIGNED_SOA

### DNSSEC14 - NO_RESPONSE

### DNSSEC14 - NO_RESPONSE_DNSKEY

### DNSSEC14 - DNSKEY_SMALLER_THAN_REC

"DNSKEY with tag {keytag} and using algorithm {algo_num} ({algo_descr}) has a "
"size ({keysize}) smaller than the recommended one ({keysizerec})."

(What does this message mean?) The size of a DNSKEY affects how secure it is. 
The impact of key size varies with different algorithms. 
(Why is it important to pay attention to this message?) DNSKEYs based on RSA 
have a recommended minimum, as well as maximum key size. To small size will 
make it less secure and too large may negatively affect performance. 

(What can I do about it?) You can contact your name server operator about the 
issue.


### DNSSEC14 - DNSKEY_TOO_SMALL_FOR_ALGO

### DNSSEC14 - DNSKEY_TOO_LARGE_FOR_ALGO

### DNSSEC14 - KEY_SIZE_OK

### DNSSEC15 - DS15_HAS_CDNSKEY_NO_CDS

### DNSSEC15 - DS15_HAS_CDS_AND_CDNSKEY

### DNSSEC15 - DS15_HAS_CDS_NO_CDNSKEY

### DNSSEC15 - DS15_INCONSISTENT_CDNSKEY

### DNSSEC15 - DS15_INCONSISTENT_CDS

### DNSSEC15 - DS15_MISMATCH_CDS_CDNSKEY

### DNSSEC15 - DS15_NO_CDS_CDNSKEY

### DNSSEC16 - DS16_CDS_INVALID_RRSIG

### DNSSEC16 - DS16_CDS_MATCHES_NON_SEP_DNSKEY

### DNSSEC16 - DS16_CDS_MATCHES_NON_ZONE_DNSKEY

### DNSSEC16 - DS16_CDS_MATCHES_NO_DNSKEY

### DNSSEC16 - DS16_CDS_NOT_SIGNED_BY_CDS

### DNSSEC16 - DS16_CDS_SIGNED_BY_UNKNOWN_DNSKEY

### DNSSEC16 - DS16_CDS_UNSIGNED

### DNSSEC16 - DS16_CDS_WITHOUT_DNSKEY

### DNSSEC16 - DS16_DELETE_CDS

### DNSSEC16 - DS16_DNSKEY_NOT_SIGNED_BY_CDS

### DNSSEC16 - DS16_MIXED_DELETE_CDS

### DNSSEC17 - DS17_CDNSKEY_INVALID_RRSIG

### DNSSEC17 - DS17_CDNSKEY_IS_NON_SEP

### DNSSEC17 - DS17_CDNSKEY_IS_NON_ZONE

### DNSSEC17 - DS17_CDNSKEY_MATCHES_NO_DNSKEY

### DNSSEC17 - DS17_CDNSKEY_NOT_SIGNED_BY_CDNSKEY

### DNSSEC17 - DS17_CDNSKEY_SIGNED_BY_UNKNOWN_DNSKEY

### DNSSEC17 - DS17_CDNSKEY_UNSIGNED

### DNSSEC17 - DS17_CDNSKEY_WITHOUT_DNSKEY

### DNSSEC17 - DS17_DELETE_CDNSKEY

### DNSSEC17 - DS17_DNSKEY_NOT_SIGNED_BY_CDNSKEY

### DNSSEC17 - DS17_MIXED_DELETE_CDNSKEY


