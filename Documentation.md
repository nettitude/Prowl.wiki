## Install Instructions

* git clone https://github.com/nettitude/prowl
* pip install -r requirements.txt

## Requirements
* BeautifulSoup
* GitPython

## Example usage
### Basic search
python prowl.py -c "Yahoo" -e "&lt;fn&gt;&lt;ln&gt;@yahoo.com"

### Search jobs
python prowl.py -c "Yahoo" -e "&lt;fn&gt;&lt;ln&gt;@yahoo.com" -j

### Search subdomains
(UDP 53 needs to be allowed outbound - otherwise slow results)  
python prowl.py -c "Yahoo" -e "&lt;fn&gt;&lt;ln&gt;@yahoo.com" -s

### Change search depth
python prowl.py -c "Yahoo" -e "&lt;fn&gt;&lt;ln&gt;@yahoo.com" -d "10" (smaller is less, larger is more pages to search)

### Proxy
python prowl.py -c "Yahoo" -e "&lt;fn&gt;&lt;ln&gt;@yahoo.com" -p "http://127.0.0.1:8080"

### Full search
python prowl.py -c "Yahoo" -e "&lt;fn&gt;&lt;ln&gt;@yahoo.com" -a
