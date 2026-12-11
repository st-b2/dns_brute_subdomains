# DNS Subdomain Brute Forcer

A simple and efficient tool for brute-forcing subdomains using DNS resolution. It is written in Python using the dnspython library and supports multithreading (20 threads by default).

## 📋 Description

The program goes through a list of possible subdomain names from a wordlist and checks whether they exist using A-record DNS queries. For every discovered subdomain, its corresponding A record is displayed.

## ✨ Features

- 🚀 Fast, dictionary-based subdomain brute-forcing
- ⏱️ Configurable DNS request timeouts (`timeout: 1.5s`, `lifetime: 3.0s`)
- 🛡️ Proper handling of common DNS errors (`NXDOMAIN`, `NoAnswer`, `Timeout`, `NoNameservers`)
- 📊 Final statistics for discovered subdomains
- 💡 Simple CLI interface

## Cloning the Repository

```bash
git clone https://github.com/st-b2/dns_brute_subdomains.git
cd dns_brute_subdomains
git clone https://github.com/st-b2/dns_brute_subdomains.git
cd dns_brute_subdomains
```
## 🚀 Usage
```bash
python brute_domains.py <domain> <wordlist_file>
```

## Dictionary format
The dictionary file must contain one subdomain per line:
```text
www
mail
api
dev
test
admin
```

## ⚠️ Disclaimer
This tool is intended solely for educational purposes and for testing the security of your own infrastructure. Using the program against domains for which you do not have express permission may violate the law. The author assumes no liability for any unauthorized use.
