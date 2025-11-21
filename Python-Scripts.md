The following scripts are used to fetch data from the FreeCAD wiki.

<br/>

## [`create_all_pages_json.py`][Script-Pages]

Fetches minimal page info for all pages of  
the wiki and saves it to [`all_pages.json`][Pages].

<br/>

## [`create_all_file_usages_json.py`][Script-Usage]

Fetches minimal file info for all files of the  
wiki and saves it to [`all_files_usage.json`][Files]

<br/>

## [`download_wiki_page.py`][Script-Page]

Fetches the wikitext of the pages found in [`all_pages.json`][Pages]  
& saves it with the corresponding path in the `wiki` folder.

<br/>

## [`download_wiki_page_html.py`][Script-HTML]

Fetches the files found in [`all_files_usage.json`][Files] and  
saves them in the corresponding path in the `wiki` folder.

<br/>


[Script-Usage]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/create_all_file_usages_json.py
[Script-Pages]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/create_all_pages_json.py
[Script-HTML]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/download_wiki_file.py
[Script-Page]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/download_wiki_page.py

[Files]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_file_usages.json
[Pages]: https://github.com/Reqrefusion/FreeCAD-Documentation-Project/blob/main/all_pages.json