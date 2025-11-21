Python scripts are made to be easily used on the local computer. Their main task is to work once. They are designed to be run more than once to speed up the work.

## [`create_all_pages_json.py`][Script-Pages]
Fetches minimal page info for all pages of  
the wiki and saves it to [`all_pages.json`][File-Pages].

## [`create_all_file_usages_json.py`][Script-Usage]
Fetches minimal file info for all files of the  
wiki and saves it to [`all_files_usage.json`][File-Usage]

## [`download_wiki_page.py`][Script-Page]
Fetches the wikitext of the pages found in [`all_pages.json`][File-Pages]  
& saves it with the corresponding path in the `wiki` folder.


## [download_wiki_file.py](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/download_wiki_file.py)
It randomly downloads all files hosted on the wiki at [`all_file_usages.json`][File-Pages] and saves them in the File subfolder.

## [download_wiki_page_html.py](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/download_wiki_page_html.py)
It is still being developed. The purpose is to download the files in [all_pages.json](https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_pages.json) as html, thus creating an offline copy of the wiki. The script first makes the language selection in order to reduce the file size. The inclusion of separate files and the last working date are also recorded which will be used later. There are still changes to be made to ensure the HTML is read locally, and there are issues within subfolders.


[Script-Usage]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/create_all_file_usages_json.py
[Script-Pages]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/create_all_pages_json.py
[Script-Page]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/download_wiki_page.py

[File-Usage]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_file_usages.json
[File-Pages]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_pages.json