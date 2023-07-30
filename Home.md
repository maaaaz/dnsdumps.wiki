## Q&A
* **What is collected ?**  
DNS records, full and differential (day-to-day comparisons), from top-level DNS zones. Enumeration is performed via NSEC walking and zone transfer (AXFR)

* **Why do you need a remote server to perform these enumerations ?**  
Because of [this](https://github.com/flotwig/TLDR-2/issues/1)