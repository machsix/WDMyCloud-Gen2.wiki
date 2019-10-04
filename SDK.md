> The content is an archive of https://developer.westerndigital.com/develop/wd/sdk.html

# <span id="intro"></span>Introduction

Apps Package is a small package management system that designed for the
My Cloud OS3 NAS devices. We refer to Add-ons in the document as Apps.
As you can see by the below image, the UI refers to Add-ons as Apps. The
SDK v2.0 provides basic functions to control packages. These controls
are: install, remove, start, and stop. You only need to use the
templates that are contained in the SDK, which are just simple shell
scripts to create an App quickly and easily without writing complex
programs.  

 

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image002.jpg)

# <span id="appspackagesdk"></span>Apps Package SDK v2.0

The Apps Package SDK v2.0 includes
**[mksapkg](/develop/wd/sdk.html#downloads) [\*\*](/develop/wd/sdk.html#mustlogin)**,
a tool that wraps your app into an Apps Package that can be installed on
a My Cloud OS3 NAS device. It also includes a sample that guides you in
creating your own app.

# <span id="getstarted"></span>Getting Started: Using mksapkg

mksapkg is a tool that helps you create your own app for My Cloud OS3
NAS devices. It is included in the Apps Package SDK v2.0, and we provide
the executable binary to run your app on our system. Users must install
libxml2 and GNU “tar” in their Linux system to run mksapkg.

    Usage: mksapkg -E -s -m [module_name]

The parameters you can use when running mksapkg in a command line are as
follows:

| **Parameter** | **Description**                            |
| ------------- | ------------------------------------------ |
| \-E           | auto-start application after install       |
| \-s           | create apkg.sign for security check        |
| \-m           | create application for specific NAS device |

Note: each device requires its own app file. Please create a separate
apps package for each device if your app is supported on multiple OS3
NAS devices. When you specify the \[module\_name\] while packaging the
app, use the following values for each supported NAS device:

| **module\_name** | **NAS device**                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------- |
| MyCloudEX2Ultra  | [WD My Cloud EX2 Ultra](https://www.wd.com/products/network-attached-storage/my-cloud-expert-series-ex2-ultra.html) |
| WDMyCloudEX4100  | [WD My Cloud EX4100](https://www.wd.com/products/network-attached-storage/my-cloud-ex4100.html)                     |
| MyCloudPR2100    | [WD My Cloud PR2100](https://www.wd.com/products/network-attached-storage/my-cloud-pr2100.html)                     |
| MyCloudPR4100    | [WD My Cloud PR4100](https://www.wd.com/products/network-attached-storage/my-cloud-pr4100.html)                     |

If you are missing the xml2 library, use the following for Fedora:

    $ yum -y install libxml2 libxml2-devel

# <span id="writeapkg"></span>Write your own apkg.rc file

All string characters cannot contain spaces except the description
field:

    Package: utelnetd (the max length is 64)Section: AppsVersion: 10.10 (the max length is 32)Packager: WD (the max length is 32)Email: support@wdc.com (the max length is 64)Homepage: http://support.wdc.com (the max length is 64)Description: This is a simple demonstration to wrapped telnet daemon. (the max length is 256)AddonShowName: utelnetd (the max length is 64)Icon: utelnetd.pngAddonIndexPage:AddonUsedPort:InstDepend:InstConflict:StartDepend:StartConflict:CenterType:UserControl:MinFWVer:MaxFWVer:IndividualFlag:

 

Note: the string values you add to apkg.rc will be used to build your
app's entry in the App Catalog [when you submit your
app](https://developer.westerndigital.com/develop/wd/submit-app-new-mcos3on.html):

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th><strong> APKG.RC File </strong></th>
<th> <strong>App Pages</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td> AddonShowName            </td>
<td> App name</td>
</tr>
<tr class="even">
<td> Version</td>
<td> App version</td>
</tr>
<tr class="odd">
<td> Description</td>
<td> App description as it will appear in the App Catalog <br />
</td>
</tr>
</tbody>
</table>

  
Here are the definitions of variables in apkg.rc:

## About UserControl

UserControl is used to control the App visibility. Based on the
parameter, the App could be visible on admin account only or both admin
and user accounts.

If the UserControl value is “1”, only the admin can see the app.

Example:

Dropbox is set to “1”, and normal user can’t see the app.

**Login by Admin:**

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image003.jpg)

**Login by User:**

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image004.jpg)

## About CenterType

If the CenterType value is “1”, and the setting page will build-in.

The CentherType value is “0”, and the setting page will pop-out.

**Setting page build-in:**

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image005.jpg)

  
**Setting page pop-out:**

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/Picture1.png)

## About MinFWVer & MaxFWVer

**MinFWVer \<= Current firmware \<= MaxFWVer**

**Format: 1.xx.xx.xx (support 6 token) **  
  
If the MaxFWVer or MinFWVer is empty and it won’t check the min version
or max version. The version limitation will check the current firmware
version when installing apps.

Example:

    MinFWVer: 1.03.00MaxFWVer: 1.04.00

If the current firmware version is 1.02.00 or 1.05.00, App installation
will return a failure.

## About IndividualFlag

  
WebUI will show some notice information for Apps. If the App is
completed by ALPHA, we will hide the information.  
  
Example:   
Note: Support for each App should be obtained through the developer
directly. The App's description in the WebUI shows support contact
information.  

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image006.jpg)

## About AddonIndexPage

If the “AddonIndexPage” is empty, the App will not provide a setting
page.

The WebUI will still show the “configure” button, but it will not
work.  

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image007.jpg)

  
Dependency & conflict rules defined by the App SDK v2.0:

 

    Package:       A…InstDepend:    BInstConflict:  CStartDepend:   DStartConflict: E, F_   App A can't install when App B is not installed_   App A can't install when App C is installed_   App A can't enable when App D is not enabled_   App A can't enable when App E or F is enabled

## About Version

Please set your version string value as **xx.xx** (ex: 0.0, 10.1, 1.10,
99.99 in whole numbers) 

When running mksapkg, it will parse apkg.rc to create apkg.xml, and
apkg.xml will be used by the App Server to get information about the
installed App.

 

**Sample:**

    <?xml version="1.0" encoding="UTF-8"?><config>  <apkg>    <item>      <procudt_id>0</procudt_id>      <custom_id>20</custom_id>      <model_id>0</model_id>      <user_control>0</user_control>      <center_type>0</center_type>      <name>utelnetd</name>      <show>utelnetd</show>      <enable>0</enable>      <version>10.10</version>      <date>20130301</date>      <inst_date></inst_date>      <path></path>      <ps_name></ps_name>      <url></url>      <url_port></url_port>      <apkg_version>WD</apkg_version>      <packager>WD</packager>      <email>support@wdc.com</email>      <homepage>http://support.wdc.com</homepage>      <inst_depend></inst_depend>      <inst_conflict></inst_conflict>      <start_depend></start_depend>      <start_conflict></start_conflict>      <description> This is a simple demonstration to wrapped telnet daemon.</description>      <icon>utelnetd.png</icon>      <MinFWVer></MinFWVer>      <MaxFWVer></MaxFWVer>    </item>  </apkg></config>

<div id="_content_wd-developer-portal_en_us_home_develop_wd_sdk_jcr_content_main-par_section_549670820_section-par_section_800024145_section-par_image_184176045">

![](https://developer.westerndigital.com/content/wd-developer-portal/en_us/home/develop/wd/sdk/_jcr_content/main-par/section_549670820/section-par/section_800024145/section-par/image_184176045/default.img.jpg)

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image008.jpg)

  
Notes:

\- The name of the directory where mksapkg is run from must match the
app name. If not, app installation will fail.

\- The app name is from “package name” in the apkg.rc file.

\- Because mksapkg will compress the current directory when making the
app, apkg will get app name which is from apkg.rc and use the name to
check. If the app name doesn’t match with the directory name, app
installation will fail.

## Shell script files

**preinst.sh:** This script is used to pre-run some commands if needed,
or for user to back up their configuration files to other places such
as: /tamp, /var/tmp or any directory on your hard drive before
installing an App.

**install.sh:** Will copy files and install App to an appropriate
folder.

**remove.sh:** Will remove the installed App from hard drive.

**init.sh:** Will create necessary symbolic links of installed App
before being executed (we suggest creating the symbolic link to /usr/bin
or /usr/sbin). If necessary, restore the configuration files backed up
through preinst.sh back to the App installation directory.

**clean.sh:** Will remove all links or files that created by init.sh.

**start.sh:** Will start App daemon.

**stop.sh:** Will stop App daemon.  
 

# <span id="namingrules"></span>Apps Package Naming Rules and Header Definition

### **APPS PACKAGE NAMING RULE**

Ex: WDMyCloudEX4 utelnetd Package v1.00\_03012013

 

### **APPS PACKAGE FILE BLOCKS**

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><h5 id="apkg-header">        apkg header       </h5></td>
</tr>
<tr class="even">
<td><h5 id="module-tar-file">      Module tar file     </h5></td>
</tr>
</tbody>
</table>

## Header structure definition

    typedef struct _APKG_HEADER_{   char           ah_magic_num[MAGIC_NUM_LEN];   char           ah_module_name[APKG_64_LEN];   char           ah_version[APKG_32_LEN];   int            ah_apkg_version;   int            ah_product_id;   int            ah_custom_id;   int            ah_model_id;   char           ah_reserve[64];   unsigned long  ah_checksum;   unsigned long  ah_length;} APKG_HEADER, *APKG_HEADER_ID;

Header magic number definition: the last byte of magic number must be
**0x5a** in App SDK v2.0

    WDMyCloudEX4: {0x4c,0x69,0x67,0x68,0x74,0x6e,0x69,0x5a}

# <span id="shellscriptcalls"></span>WHEN WILL SHELL SCRIPT FILES BE CALLED?

When the Web UI uploads an App package, it is installed to:
```
Example : module name is (MNAME) = utelnetd
default install path: (INST_PATH) = /mnt/HD/HD_a2/Nas_Prog/$MNAME
default upload path: (UPLOAD_PATH) = /mnt/HD/HD_a2/Nas_Prog/_install
```

The install and upload path is scanned dynamically by the App server
when daemon is initiated.

 

When installing a new App, the following shell script will be called:
```bash
    $UPLOAD_PATH/install.sh $UPLOAD_PATH $INST_PATH
    $INST_PATH/init.sh $INST_PATH
```

 

When removing an App, the following shell script will be called:
```
$INST_PATH/stop.sh
$INST_PATH/clean.sh
$INST_PATH/remove.sh $INST_PATH
```

 

When enabling an App, the following shell script will be called:
```
$INST_PATH/start.sh
```
 

When disabling an App, the following shell script will be called:
```
$INST_PATH/stop.sh
```

  
![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image007.jpg)

 

When re-installing an App, the following shell script will be called:

    $INST_PATH/stop.sh$INST_PATH/clean.sh$INST_PATH/preinst.sh $INST_PATH$INST_PATH/remove.sh $INST_PATH$UPLOAD_PATH/install.sh $UPLOAD_PATH $INST_PATH$INST_PATH/init.sh $INST_PATH

When your app has its own configure file settings, you need to backup
these files to other place in preinst.sh script file and copy files back
in init.sh. Because remove.sh will remove all configuration files of
this App on the hard disk and reinstall it in install.sh. Beware of
incorrect shell script files which may cause the system to crash. For
example, without the remove link from hard drive correctly, it may cause
the system to format hard drive failure due to hard drive can't be
un-mounted.

# <span id="appserver"></span>App Server

  - The App Server will scan all volume to find out the installed Apps
    and enable it, if necessary
  - The App Server will control and maintain installed database of Apps
  - Apps Server will provide interface to run shell script file from Web
    GUI

The main purpose of Apps SDK v2.0 is implemented the App dependencies
and configuration check.

# <span id="sampleapppkg"></span>Sample App Package Without a Web UI

Prepare the necessary binaries of your application, and create a folder
name that is the same name as the Package field in the apkg.rc file.

```bash
$ ls -R.
apkg.rc
bin
clean.sh
init.sh
install.sh
preinst.sh
remove.sh
start.sh
stop.sh
./bin/utelnetd
```

 

**Create your own apkg.rc file**
```
Package:            utelnetd
Version:            10.10
Packager:           WD
Email:              support@wdc.com
Homepage:           http:// support.wdc.com
Description:        This is a simple demonstration to wrapped telnet daemon.
Icon:               utelnetd.png
AddonShowName:      utelnetd
AddonIndexPage:
AddonUsedPort: 
InstDepend:
InstConflict: 
StartDepend: 
StartConflict:
CenterType:
UserControl:
MinFWVer:
MaxFWVer:
```

 

**Write preinst.sh**
```bash
#!/bin/sh
path_src=$1
path_des=$2
#we do nothing here for utelnetd
```

 

**Write install.sh** (most apps will use this example)
```bash
#!/bin/sh
path_src=$1
path_des=$2
mv $path_src $path_des
```

 

**Write remove.sh** (most apps will use this example)
```bash
#!/bin/sh
path=$1
rm -f /usr/bin/utelnetd 2> /dev/null
rm -f /var/www/utelnetd >/dev/null
rm -rf $path
```

 

**Write init.sh**

```bash
#!/bin/sh

path=$1

#create link
ln -s $path/sbin/utelnetd /usr/bin/utelnetd
ln -s $path/var/www/utelnetd /var/www

#cmd on pre-install
idx=0
while [ $idx -lt 7 ]; do
     mknod /dev/ptyp$idx c 2 $idx 2>/dev/null
     mknod /dev/ttyp$idx c 3 $idx 2>/dev/null
     idx=`expr $idx + 1`
done
```

**Write clean.sh**
```bash
#!/bin/sh

#remove link
rm -f /usr/bin/utelnetd  2> /dev/null
rm -f /var/www/utelnetd >/dev/null
rm -f /dev/ttyp*
rm -f /dev/ptyp*
```
 

**Write start.sh**

```bash
#!/bin/sh

#start daemon
utelnetd -d
```

**Write stop.sh**

```bash
#!/bin/sh

#stop daemon
killall utelnetd
```

**Create Apps package using mksapkg**

 ```bash
[hostname ~ /mksapkg/utelnetd]$ ls
apkg.rc  bin  clean.sh  init.sh  install.sh  preinst.sh  remove.sh  start.sh  stop.sh
[hostname ~ /mksapkg/utelnetd]$ mksapkg -E -s -m WDMyCloudEX4
============================================
        mksapkg version: v1.1
============================================
utelnetd/
utelnetd/remove.sh
utelnetd/apkg.rc
utelnetd/clean.sh
utelnetd/apkg.sign
utelnetd/bin/
utelnetd/bin/utelnetd
utelnetd/utelnetd.png
utelnetd/init.sh
utelnetd/apkg.xml
utelnetd/install.sh
utelnetd/stop.sh
utelnetd/start.sh
utelnetd/preinst.sh
***[../WDMyCloudEX4_utelnetd_1.00.bin(06192013)]

NAS type:               WDMyCloudEX4
module name:            utelnetd
module versioin:        1.00
packager:               WD

header length:          26659
header checksum:        E40297BE

Add-ons "../WDMyCloudEX4_utelnetd_1.00.bin(06192013)" create!
```
 

**What happens when the installed App doesn’t work?**

If an App is not installed correctly, then the package will not install,
remove, enable, or disable due to improper shell script files creation.
It is easy to solve this error by removing the installed package folder
and sending a rescan command to the APKG daemon.

```bash
# rm -rf /mnt/HD/HD_a2/Nas_Prog/utelnetd
# kill -USR1 `pidof apkg`
```

When you are at the stage of development, it is recommended not to
install other Apps. This is because a clean environment will help you to
reduce development time for debugging.

# <span id="createwebpage"></span>Create web page

Check these items in the apkg.rc file:
```
Package:            hello
...
Icon:               hello.png
AddonShowName:      hello
AddonIndexPage:     index.html
AddonUsedPort:      
```

Note: If your package does not require a GUI, make sure the
AddonIndexPage field is empty.

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image012.png)

In the Application page, we need to have an App icon and the recommended
icon size is 128xn or nx128 (n \> 128).

Icon naming rules: Package\_name.png.

When package name is hello, you should rename icon file as hello.png.
And make sure the icon can be found in the /var/www/hello/hello.png.   
Put your html, jpg, css files in the webpage directory. You should link
webpage to /var/www/hello, because the root path of web server is
/var/www.   
When you implement cgi functions, you should link to /var/www/cgi-bin.
Just write it down on init.sh script file. And remember to add remove
link command on clean.sh script file.

```bash
ln -s $path/webpage /var/www/hello
ln -s $path/cgi/* /var/www/cgi-bin/
```

**Make sure the path of index file is correct. ex:**

```bash
AddonIndexPage:     index.html  -> you should have this file in /var/www/hello/index.html
AddonIndexPage:     /web/index.html -> you should have this file in /var/www/hello/web/index.html
```

  
![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image013.jpg)

# <span id="multilang"></span>Multi-language Support

<span>We support multiple languages in the app’s description. Please put
language xml file to Addon\_Name/web/desc.xml and link the language file
to /var/www/Addon\_Name in init.sh when creating the addon
package.</span>

1\. Put language xml file to the add-on folder. 

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/newBGs/wd/image009.png)

  
2\. Add link command for the desc.xml file to init.sh
```
WEBPATH="/var/www/aMule/"
Path=” /mnt/HD/HD_a2/Nas_Prog/aMule”

ln -s $path/web/desc.xml  $WEBPATH
```
  
You can put “desc.xml” to anywhere in add-on package, but you must link
the page to its folder.

The Web UI will check the “desc.xml” file to show the indicated
language.  

![](https://developer.westerndigital.com/content/dam/developer-portal/portal-assets/Page-Images/Picture2.png)

  
The desc.xml example for Icecast:
```xml
<?xml version="1.0" encoding="utf-8"?>
<config>
  <en-US>A free server software for streaming multimedia.</en-US>
  <cs-CZ>Bezplatný serverový software pro vysílání multimediálního obsahu.</cs-CZ>
  <de-DE>Eine kostenlose Serversoftware für das Streaming von Multimedia-Inhalten.</de-DE>
  <es-ES>Software gratuito de servidor para transmitir contenido multimedia.</es-ES>
  <fr-FR>logiciel serveur gratuit de diffusion de contenus multimédias.</fr-FR>
  <hu-HU>Ingyenes kiszolgálószoftver a multimédiás tartalmak adatfolyam útján történ_ továbbításához.</hu-HU>
  <it-IT>software server gratuito per lo streaming dei contenuti multimediali.</it-IT>
  <ja-JP>マルチメディア ストリーミング用の無料サーバー ソフトウェア。</ja-JP>
  <ko-KR>멀티미디어 스트리밍을 위한 무료 서버 소프트웨어.</ko-KR>
  <no-NO>Et gratis serverprogram for direkteavspilling av multimedia.</no-NO>
  <nl-NL>Een gratis serversoftware voor het streamen van multimedia.</nl-NL>
  <pl-PL>Bezp_atne oprogramowanie serwerowe do strumieniowych transmisji danych multimedialnych.</pl-PL>
  <pt-BR>Um software de servidor gratuito para fazer transmissão multimídia.</pt-BR>
  <ru-RU>Бесплатное серверное программное обеспечение для потокового воспроизведения мультимедиа.</ru-RU>
  <sv-SE>En gratis serverprogramvara för strömning av multimedia.</sv-SE>
  <tr-TR>Multimedya akı_ına yönelik ücretsiz bir yazılım.</tr-TR>
  <zh-CN>用于流式传输多媒体的免费服务器软件。</zh-CN>
  <zh-TW>用於串流多媒體的免費伺服器軟體。</zh-TW>
</config>
```
 

Note: the translated app descriptions you add to desc.xml will be used
to build your app's entry in the App Catalog [when you submit your
app](https://developer.westerndigital.com/develop/wd/forms/mcos3on/submit-app-new-mcos3on.html).

 

As you can see from the desc.xml example, your app can be added to the
App Catalog in the following regions & locales:

en-US - English (United States)

cs-CZ - Czech (Czechia)

de-DE - German (Germany)

es-ES - Spanish (Spain)

fr-FR - French (France)

hu-HU - Hungarian (Hungary)

it-IT - Italian (Italy)

ja-JP - Japanese (Japan)

ko-KR - Korean (South Korea)

no-NO - Norwegian (Norway)

nl-NL - Dutch (Netherlands)

pl-PL - Polish (Poland)

pt-BR - Portuguese (Brazil)

ru-RU - Russian (Russia)

sv-SE - Swedish (Sweden)

tr-TR - Turkish (Turkey)

zh-CN - Chinese (China)

zh-TW - Chinese (Taiwan)

# <span id="downloads"></span>Downloads

Visit the [Downloads
page](/develop/wd/sdk/downloads.html#main-par_reference) to get the Apps
Package SDK & compilers [\*\*](#mustlogin)

**<span>\*\*</span>  **<span id="mustlogin"></span>Requires a free
Developer Portal account - [click
here](https://account.wdc.com/devportal) to register

</div>
