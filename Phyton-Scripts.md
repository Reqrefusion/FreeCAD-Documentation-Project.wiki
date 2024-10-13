Python scripts are made to be easily used on the local computer. Their main task is to work once. They are designed to be run more than once to speed up the work.
## [create_all_pages_json.py](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/create_all_pages_json.py)
This script creates a file called [all_pages.json](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_pages.json) that contains all the pages in the wiki. Since the relevant API can only display 500 pages at a time, it is needed to simplify the operation.

## [create_all_file_usages_json.py](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/create_all_file_usages_json.py)
Similarly, this script creates an [all_file_usages.json](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_file_usages.json) file containing all the files used in the wiki. The aim here is to provide convenience by exceeding the 500 impression limit.

## [download_wiki_page.py](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/download_wiki_page.py)
It downloads the pages in [all_pages.json](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_pages.json) randomly as wikitext. Here it creates separate subfolders for languages.

## [download_wiki_file.py](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/download_wiki_file.py)
It randomly downloads all files hosted on the wiki at [all_file_usages.json](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_file_usages.json) and saves them in the File subfolder.

## [download_wiki_page_html.py](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/download_wiki_page_html.py)
It is still being developed. The purpose is to download the files in [all_pages.json](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_pages.json) as html, thus creating an offline copy of the wiki. The script first makes the language selection in order to reduce the file size. The inclusion of separate files and the last working date are also recorded which will be used later. There are still changes to be made to ensure the HTML is read locally, and there are issues within subfolders.