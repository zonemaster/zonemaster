### Unspecified - CANNOT_CONTINUE

"Not enough data about {domain} was found to be able to run tests."

(What does this message mean?) The domain does not meet the basic requirements 
that it needs to function.

(Why is it important to pay attention to this message?) The domain will need at 
least one responding authoritative name server serving the zone, with correctly 
configured SOA and NS records. In addition, the name servers of the parent 
domain must respond with a correct delegation. Without these basic requirements
not resources that depends on the domain (web, mail, etc) will function.

(What can I do about it?) You should contact your registrar and/or name server 
operator about the issue.
