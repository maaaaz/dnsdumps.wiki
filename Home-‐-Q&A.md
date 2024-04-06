## Q&A
* **What is collected ?**  
DNS records, full and differential (day-to-day comparisons, to find newly registered domains), from certain top-level DNS zones.  
Enumeration is performed through NSEC walking and zone transfer (AXFR) on eligible zones.  

* **Why do you need a remote server to perform these enumerations ? Why can't you just use a Github Actions workflow ?**  
Because of [this](https://github.com/flotwig/TLDR-2/issues/1)  

* **When do you perform the enumeration ?**  
See [this](https://github.com/atenreiro/opensquat/issues/87#issuecomment-1614262643)

* **Which other sources do you plan to integrate ?**  
At least:
  * Everything [here](https://github.com/monoidic/TLDR2/issues/1)
  * https://github.com/trickest/zip
  * https://github.com/maaaaz/dnsdumps/issues/1 

* **Where can I find some other Newly Registered Domains for free ?**  
https://www.whoisds.com/newly-registered-domains (https://github.com/PeterDaveHello/nrd-list-downloader)
