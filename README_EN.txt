* README_EN.txt
* 2026.12.14
* wcroot

1. DESCRIPTION
2. LICENSE
3. REPOSITORIES
4. DEPENDENCIES
5. CATALOG CONTENT DESCRIPTION
6. DISTRIBUTION
7. INSTALLATION
8. LINKS
9. AUTHOR

-------------------------------------------------------------------------------
1. DESCRIPTION
-------------------------------------------------------------------------------
Root of various configuration files for applications and plugins to
search, filter, merge and replace source files in working copies or source
files directory trees.

-------------------------------------------------------------------------------
2. LICENSE
-------------------------------------------------------------------------------
The MIT license (see included text file "license.txt" or
https://en.wikipedia.org/wiki/MIT_License)

-------------------------------------------------------------------------------
3. REPOSITORIES
-------------------------------------------------------------------------------
Primary:
  * https://github.com/andry81/wcroot/branches
    https://github.com/andry81/wcroot.git
First mirror:
  * https://sf.net/p/contools/wcroot/ci/master/tree
    https://git.code.sf.net/p/contools/wcroot
Second mirror:
  * https://gitlab.com/andry81/wcroot/-/branches
    https://gitlab.com/andry81/wcroot.git

-------------------------------------------------------------------------------
4. DEPENDENCIES
-------------------------------------------------------------------------------
* Notepad++  
  https://github.com/notepad-plus-plus/notepad-plus-plus  

  Plugins:

    * Multireplace  
      https://github.com/daddel80/notepadpp-multireplace  

    * DirSizeCalc  
      https://www.ghisler.ch/board/viewtopic.php?t=18021  

* Total Commander  
  https://www.ghisler.com  

  Extensions:

    * tacklebar  
      https://github.com/andry81/tacklebar  

-------------------------------------------------------------------------------
5. CATALOG CONTENT DESCRIPTION
-------------------------------------------------------------------------------

<root>
 |
 +- /deploy/notepadpp/plugins/MultiReplace/lists
 |  |
 |  +- /bat
 |  |   #
 |  |   # Find and replace in Windows Batch files.
 |  |
 |  +- /changelog
 |  |   #
 |  |   # Find and replace in changelog files.
 |  |
 |  +- /cpp
 |  |   #
 |  |   # Find and replace in `cpp` files.
 |  |
 |  +- /tacklebar
 |  |   #
 |  |   # Find and replace in `tacklebar` file path lists.
 |  |
 |  +- /totalcmd
 |      #
 |      # Find and replace in `Total Commander` button bar files.
 |
 +- /deploy/totalcmd/config
    |
    +- /wincmd.ini
        #
        # `Total Commander` templates for `Find Files` dialog.

-------------------------------------------------------------------------------
6. DISTRIBUTION
-------------------------------------------------------------------------------
Catalog of applications, tools, modules and files included in the distribution:

  * List files for Notepad++ MultiReplace plugin using from Notepad++.

-------------------------------------------------------------------------------
7. INSTALLATION
-------------------------------------------------------------------------------

* deploy/totalcmd/config/wincmd.ini

  Copy into `wincmd.ini` config of `Total Commander`.

-------------------------------------------------------------------------------
8. LINKS
-------------------------------------------------------------------------------

* https://gist.github.com/andry81/d278e6d129ca1af326eafb67470a2ae3 :
  `Changelog files organization`

-------------------------------------------------------------------------------
9. AUTHOR
-------------------------------------------------------------------------------
Andrey Dibrov (andry at inbox dot ru)
