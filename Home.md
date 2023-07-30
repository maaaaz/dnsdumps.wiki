## Q&A
* **What is collected ?**  
DNS records, full and differential (day-to-day comparisons, to find newly registered domains), from top-level DNS zones.  
Enumeration is performed through NSEC walking and zone transfer (AXFR) on eligible domains.  

* **Why do you need a remote server to perform these enumerations ? Why can't you just use a Github Actions workflow ?**  
Because of [this](https://github.com/flotwig/TLDR-2/issues/1)