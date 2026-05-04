1) Reconnaissance (foot printing)
2) Scanning
3) Gaining access  
4) Maintaining access
5) Covering tracks
 
1. Reconnaissance: To gathering the information for target site.
   they using deferent tools inside:
    1.Passive reconnaissance
    2.active reconnaissance
    1. passive reconnaissance: it is not a interaction to the target without it will be gathering the information.
      ex: 1. Searching target information on google 
          2. checking the profiles in LinkedIn.
          3. Reviewing public DNS record.
          4. using the whois lookup service 
            ex: whois google.com
    2. Active reconnaissance: we are interact to the target to getting some information.
        ex: ping command to checking the site are not are also target and ip address quaries
           ping google.com
    DNS: used for convert domain name in the ip address
    ex: 1. Nslookup (to checking the target domain DNA information.
        2. dig google.com (getting from DNS information )
  3. networking scanning
   nmap -sV (to scanning the network and also to checking the target domain running service)
  Tools used in reconnaissance:
 serveral tools help gather information during the phase:-
  whois: Retrieves domain registration system
  the Harvester : collects email addresses and domain registration details.
     ex: the Harvester -d google .com -b duckduckgo (used to checking mail id)
  Recon-ng  : a powerfull reconnaissance frame work.
  Google Dorking: uses advanced google search operators to find sensitive data.
 it is a advanced an searching using specialize google search.
 they are some commands:
 1. SITE (operator are commands)
  for the first operator is site, using site operator to find the result specific domain.
   ex: site:nasa.gov
       site : testfire.net
 2. filetype: used to checking the specific file's
    ex: filetype :pdf
        site: nasa.gov:filetype:pdf.txt
 3. intitle: to checking that page to that target site.
    ex: site testfire.net (intitle:login)
 4. inrul: search for keywords in the URL 
   ex: inurl: admin

   
     
     
   