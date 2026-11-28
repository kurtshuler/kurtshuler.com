---
title: "Kindle Book to PDF or EPUB on a Mac, Using Parallels"
slug: "kindle-book-to-pdf-or-epub-on-mac-with-parallels"
date: 2026-11-28
draft: false
build:
  list: never
  render: always
sitemap:
  disable: true
description: "A step-by-step tutorial for turning a Kindle book you bought into a DRM-free PDF or EPUB on an Apple Silicon Mac: Windows 11 ARM in Parallels for two steps, the Kindle 1.1.5634 app installed by hand, Satsuoni's DeDRM_tools v10.0.35 archiver, and Calibre with the KFX Input plugin. Every click, with screenshots."
summary: "Every guide says the Windows Kindle app won't run on an Apple Silicon Mac. The Microsoft Store refuses to install it, but the app works fine if you install it another way. Here is every step, with screenshots, from an empty Parallels VM to a PDF or EPUB on your Mac."
tags: ["kindle", "calibre", "dedrm", "ebooks", "pdf", "epub", "mac", "parallels"]
categories: ["How-to"]
showTableOfContents: true
showHero: false
---

{{< figure src="featured.jpg" figureClass="fig-right fig-50" alt="A Pride and Prejudice PDF open in Preview, with the same book as an EPUB in a narrow e-book viewer window in front" caption="Where this ends up: a book you bought, as a PDF and an EPUB on your Mac." >}}

I bought a textbook on Amazon. It was not cheap. Then I tried to read it the way I read everything else (on a big screen, next to my notes, in a PDF reader I can search and annotate) and found out I couldn't. It only opens in Amazon's Kindle app.

The free tools that fix this all assume a Windows PC with an Intel or AMD processor. I have an Apple Silicon Mac. Every guide I found said the new Kindle app does not run on Windows for ARM, which is what an Apple Silicon Mac runs in a virtual machine. It turns out that is only half true. The Microsoft Store refuses to install it, but the app itself works fine if you install it another way. This post is every step, in order, with screenshots.

## Before you start: is this legal?

I'm not a lawyer, and the answer depends on where you live. Removing DRM is restricted in many countries even for books you bought (the US DMCA and EU copyright law both have anti-circumvention rules). What I do is convert books I bought, for my own reading, on my own devices. I don't share the files, and you shouldn't either.

## Why not just use Kindle for Mac?

Because nothing free can read its books anymore. The current Kindle for Mac app hides its encryption key somewhere nobody has found, older versions can no longer download books (Amazon blocks them on its servers), and Amazon removed the "Download & Transfer via USB" option in February 2025. The one route that still works runs through the Windows Kindle app. So the plan is: Windows in a virtual machine for two steps, everything else on the Mac.

## Why Parallels and not UTM?

I tried UTM first. UTM is a front end for QEMU, which in "Emulate" mode runs Intel code in software. I downloaded the normal Windows 11 installer, and it was unusably slow. Apple Silicon can only run the ARM version of Windows at full speed, and ARM Windows runs Intel apps through a built-in translator called Prism. Parallels sets up ARM Windows for you, automatically, and has a 14-day free trial. UTM in "Virtualize" mode with an ARM Windows installer should also work, but I haven't tested it.

## What do you need?

| Item | Where to get it |
|---|---|
| An Apple Silicon Mac | M1 or later |
| Parallels Desktop | [parallels.com](https://www.parallels.com/products/desktop/) (14-day free trial) |
| Satsuoni's DeDRM_tools, **v10.0.35** | [GitHub releases page](https://github.com/Satsuoni/DeDRM_tools/releases) (you only need one program from it) |
| Calibre for Mac, plus its free KFX Input plugin | [calibre-ebook.com](https://calibre-ebook.com/download_osx) |

Plan on about an hour the first time, most of it waiting for Windows to install.

## Step 1: Install Parallels and Windows 11

1. Install Parallels Desktop.
2. Let it download and install Windows 11. On Apple Silicon it is always the ARM version.
3. When Windows asks for a product key, choose **I don't have a product key**. Unactivated Windows is fine for this.

## Step 2: Stop Microsoft Store updates

The tool that extracts your books only works with one specific build of the Kindle app. If Windows updates Kindle behind your back, the tool stops working. So before anything else, open the **Microsoft Store**, click your profile picture, choose **Settings**, and turn **App updates** off.

{{< figure src="img/01-store-updates-paused.jpg" alt="Microsoft Store settings with App updates paused" caption="Notice it says paused, not off. On 1 January the Store would quietly update Kindle and break everything." >}}

That toggle only pauses updates. To block them for good, open an administrator PowerShell: click Start, type `powershell`, right-click **Windows PowerShell**, choose **Run as administrator**, and click **Yes**. Then paste:

```powershell
New-Item -Path HKLM:\SOFTWARE\Policies\Microsoft\WindowsStore -Force | Out-Null
Set-ItemProperty -Path HKLM:\SOFTWARE\Policies\Microsoft\WindowsStore -Name AutoDownload -Value 2 -Type DWord
Get-ItemProperty HKLM:\SOFTWARE\Policies\Microsoft\WindowsStore
```

{{< figure src="img/02-admin-powershell-policy.jpg" alt="Administrator PowerShell showing AutoDownload set to 2" caption="The first line of the output should show `AutoDownload : 2`." >}}

## Step 3: Watch the Microsoft Store say no

Search the Microsoft Store for Amazon Kindle. On ARM it may not show up in search at all. If so, press **Win+R** and run `ms-windows-store://pdp/?productid=9P8JQ0JJSTLL` to open the listing directly. You'll see this:

{{< figure src="img/03-store-will-not-work.jpg" alt="Microsoft Store listing for Amazon Kindle saying This app will not work on your device" caption="This is where most guides stop. Don't." >}}

That message comes from how Amazon labels the package, not from anything the app actually needs. So we'll get the same package straight from Microsoft's servers.

## Step 4: Download Kindle from Microsoft's own servers

1. In Edge inside Windows, go to [store.rg-adguard.net](https://store.rg-adguard.net). It generates direct download links from the Microsoft Store.
2. Set the dropdown to **ProductId**, type `9P8JQ0JJSTLL`, set the next dropdown to **Retail**, and click the checkmark.
3. Download exactly two files: the Kindle `1.1.5634.0 ... .msixbundle` (532 MB) and `Microsoft.VCLibs.140.00.UWPDesktop ... x64 ... .appx`.

{{< figure src="img/04-rg-adguard-files.jpg" alt="rg-adguard results listing the Kindle 1.1.5634 bundle and dependencies" caption="You need the two green rows. Ignore every .BlockMap. The links expire within the hour." >}}

Keep a copy of that .msixbundle somewhere safe. It's the build the extraction tool matches, and old builds disappear from these link generators.

## Step 5: Install it with PowerShell

Open a normal PowerShell (Start, type `powershell`, click it). Parallels shows your Mac's home folder as `\\Mac\Home`, so your Mac Downloads folder is right there. Copy the Kindle bundle onto Windows' own disk first; installing from the shared folder can fail.

```powershell
cd \\Mac\Home\Downloads
Add-AppxPackage -Path .\Microsoft.VCLibs.140.00.UWPDesktop_14.0.33728.0_x64__8wekyb3d8bbwe.appx
mkdir C:\Kindle
Copy-Item .\AMZNKindle.AmazonKindleReadingApp_1.1.5634.0_neutral_~_m1sc522ngdk36.Msixbundle C:\Kindle\
cd C:\Kindle
Add-AppxPackage -Path .\AMZNKindle.AmazonKindleReadingApp_1.1.5634.0_neutral_~_m1sc522ngdk36.Msixbundle
```

{{< figure src="img/05-add-appxpackage.jpg" alt="PowerShell after Add-AppxPackage installs the Kindle bundle with no output" caption="No news is good news. PowerShell prints nothing when the install works." >}}

## Step 6: Take a snapshot

In the Mac menu bar choose **Actions > Take Snapshot** and call it something like "Kindle 1.1.5634 installed". If Kindle ever updates itself anyway, revert to this snapshot and you're back in business in seconds.

{{< figure src="img/06-parallels-snapshot.jpg" alt="Parallels Take Snapshot dialog named Kindle 1.1.5634 installed" caption="Cheap insurance. (Desktop icons blurred.)" >}}

## Step 7: Sign in and download your books

1. Start Kindle and sign in with your Amazon account.
2. Check the build: **Settings > About Kindle** should say **Version: 1.1.5634**.
3. Double-click each book you want, and wait until it finishes downloading.
4. **Close Kindle completely.** Press Ctrl+Shift+Esc and end any Kindle process that's still running.

{{< figure src="img/07-about-kindle-version.jpg" alt="About Kindle dialog showing version 1.1.5634" caption="The build number that has to match the extraction tool. (Device name redacted.)" >}}

For the screenshots from here on I used a public-domain novel, Pride and Prejudice, instead of my textbook.

{{< figure src="img/08-kindle-library.jpg" alt="Kindle library with Pride and Prejudice downloaded and other books in the cloud" caption="Only books downloaded to this PC get extracted. No cloud icon means downloaded." >}}

## Step 8: Run the archiver

From the [DeDRM_tools GitHub releases page](https://github.com/Satsuoni/DeDRM_tools/releases), expand **Assets** under v10.0.35 and download `DeDRM_tools.zip`. Don't let the **Pre-release** label put you off: v10.0.35 is the release that adds support for Kindle 1.5634. Extract it to `C:\DeDRM_tools` inside Windows (not the Mac shared folder). Then, with Kindle closed:

{{< figure src="img/09-github-release-assets.jpg" alt="GitHub release page for DeDRM_tools v10.0.35 with Assets expanded" caption="Expand Assets, then download DeDRM_tools.zip. Pre-release is fine." >}}

```powershell
cd C:\DeDRM_tools
.\MSIXKFXArchiver_x64_1_5634.exe
```

When it finishes, a new `archived_kfx` folder holds one `.kfx-zip` per downloaded book.

{{< figure src="img/10-dedrm-tools-folder.jpg" alt="DeDRM_tools folder showing the archiver, archived_kfx and the key files" caption="Run the archiver; it creates archived_kfx. This is the step nobody had published working on an Apple Silicon Mac." >}}

{{< figure src="img/11-archived-kfx.jpg" alt="archived_kfx folder containing one kfx-zip file named by ASIN" caption="One file per book, named by its Amazon ASIN." >}}

**Here's something I didn't expect: those files are already DRM-free.** Other guides, including the best one I found, tell you to load the key file the archiver also writes (`oldbooks.k4i`) into a second Calibre plugin called DeDRM. I tested it: with DeDRM switched off and no key loaded, a DRM-protected textbook still imported and converted fine. So you don't need DeDRM or the key. Keep `oldbooks.k4i` somewhere private anyway, in case you ever need the fallback at the end.

{{< alert >}}
**If you ask for help online, don't paste the archiver's full output.** It includes a line starting with `Working secret` that's derived from your Amazon account.
{{< /alert >}}

Copy the books to the Mac:

```powershell
mkdir \\Mac\Home\Documents\Kindle
Copy-Item C:\DeDRM_tools\archived_kfx\*.kfx-zip \\Mac\Home\Documents\Kindle\
```

That's the end of Windows. Everything from here runs natively on the Mac.

## Step 9: Set up Calibre on the Mac

1. Install [Calibre](https://calibre-ebook.com/download_osx) and open it.
2. **KFX Input:** Preferences > Plugins > **Get new plugins**, search `KFX Input`, install, restart. It's the only plugin you need.
3. **Add the From KFX button:** Preferences > **Toolbars & menus** > **The main toolbar**, select **From KFX** under Available actions, click the arrow, **Apply**.

{{< figure src="img/12-calibre-preferences.jpg" alt="Calibre Preferences window" caption="Both settings live here." >}}

{{< figure src="img/13-kfx-input-plugin.jpg" alt="Calibre Plugins list showing KFX Input installed" caption="KFX Input is the only plugin you need." >}}

{{< figure src="img/14-from-kfx-toolbar.jpg" alt="Calibre Toolbars and menus with From KFX in the current actions" caption="One-time setup." >}}

## Step 10: Import and convert

Drag the `.kfx-zip` files from `Documents/Kindle` into Calibre, then look at the Formats line. **KFX** means it's ready to convert. **KFX-ZIP** means something went wrong; see the fallback at the end.

{{< figure src="img/15-calibre-imported-kfx.jpg" alt="Calibre library with Pride and Prejudice imported, Formats KFX" caption="KFX means ready to convert." >}}

Now convert. Calibre gives you two ways, and they're not the same:

| Method | Formats offered | Use it for |
|---|---|---|
| **From KFX** toolbar button | Depends on the book. Novels: **EPUB only**. Textbooks and comics (fixed layout): **EPUB, PDF, CBZ** | The book in its native layout. For a textbook, choose PDF |
| Right-click > **Convert books > Convert individually** | Any: PDF, EPUB, AZW3, MOBI... | A format From KFX doesn't offer, most often a **PDF of a novel**. Or to change fonts, margins and page size |

{{< figure src="img/16-from-kfx-novel.jpg" alt="From KFX menu offering only EPUB for a novel" caption="A novel: From KFX offers EPUB only." >}}

{{< figure src="img/17-from-kfx-textbook.jpg" alt="From KFX menu offering EPUB, PDF and CBZ for a textbook" caption="A textbook: EPUB, PDF and CBZ. (Book details blurred.)" >}}

**Why From KFX for textbooks?** Calibre's own converter was built for books whose text rewraps to fit the screen. Textbooks, comics and manga are often fixed-layout: every page laid out like the printed one. From KFX skips Calibre's converter and builds the file straight from the Kindle book. On my textbook it was faster and the PDF was clearly better.

{{< figure src="img/18-calibre-jobs.jpg" alt="Calibre Jobs window showing a conversion at 1 percent" caption="Click Jobs at the bottom right to watch. The percentage can sit still for minutes on a big book." >}}

{{< figure src="img/19-calibre-formats-done.jpg" alt="Calibre details panel listing EPUB, KFX and PDF formats" caption="Done. Right-click, Open containing folder." >}}

## PDF or EPUB?

PDF keeps fixed pages, which suits a laptop or big monitor and annotating. EPUB normally reflows to fit the screen, better on a phone or e-reader. The catch: a fixed-layout Kindle book gives you a fixed-layout EPUB. My textbook's EPUB looked perfect in Calibre's viewer, but the text didn't reflow at all. For a book like that, PDF is the better choice.

{{< figure src="img/20-pdf-in-preview.jpg" alt="Pride and Prejudice PDF open in Preview at Chapter 2" caption="The PDF: fixed pages, searchable text." >}}

{{< figure src="img/21-epub-wide.jpg" alt="Pride and Prejudice EPUB in a wide Calibre viewer window" caption="The EPUB in a wide window. (The edition's sidebar notes are blurred.)" >}}

{{< figure src="img/22-epub-narrow.jpg" alt="The same EPUB in a phone-width window, text rewrapped" caption="The same page at phone width. A novel reflows; a textbook won't." >}}

## What if it doesn't work?

| Symptom                                                                    | Fix                                                                                 |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Kindle doesn't appear in Microsoft Store search                            | Expected on ARM. Use Win+R and the link in Step 3                                   |
| `Add-AppxPackage` names a missing package                                  | Download that package's x64 file from the same rg-adguard page and install it first |
| Archiver finds no books                                                    | Kindle still running, books not downloaded, or the build isn't 1.1.5634             |
| `MSIXKFXArchiver_x64_1_5634.exe` archiver says "Could not get any secrets" | Move the DeDRM_tools folder to `C:\Data` and run it again                           |
| "Layout that is incompatible with calibre conversion"                      | Fixed-layout book. Use From KFX                                                     |
| It worked last month and now it doesn't                                    | Kindle updated. Revert to the Step 6 snapshot                                       |
| Book imports as KFX-ZIP                                                    | Use the DeDRM fallback below                                                        |

### The DeDRM fallback (you probably won't need it)

With this archiver I never needed it. But if a book ever imports as **KFX-ZIP**, install the DeDRM plugin and give it the key file:

1. **Preferences > Plugins > Load plugin from file**, choose `DeDRM_plugin.zip` from the DeDRM_tools download (the zip itself, don't unzip it), and restart Calibre.

{{< figure src="img/23-dedrm-plugin.jpg" alt="Calibre Plugins list showing DeDRM 10.0.35" caption="DeDRM installed." >}}

2. Select **DeDRM**, click **Customize plugin**, then **Kindle for Mac/PC ebooks**. Don't use the "Set Keyfile" button.

{{< figure src="img/24-dedrm-customize.jpg" alt="Customize DeDRM dialog with Kindle for Mac/PC ebooks highlighted" caption="Kindle for Mac/PC ebooks, not Set Keyfile." >}}

3. Click **Import Existing Keyfiles**, choose `oldbooks.k4i` from the same archiver run, close the list, click **OK** (Cancel throws your change away), and restart Calibre.
4. Delete the book from Calibre and drag it in again. DeDRM only works at import time.

{{< figure src="img/25-dedrm-import-keyfile.jpg" alt="DeDRM Kindle key list with the Import Existing Keyfiles button" caption="Import Existing Keyfiles, then OK, then restart." >}}

## The bottom line

Every free conversion route on a Mac is dead except this one, and this one depends on a single Kindle build that Amazon can switch off whenever it likes. If you have Kindle books you care about, convert them now, while it still works. After that, it's about five minutes per new book.

## Sources

- [Satsuoni DeDRM_tools releases](https://github.com/Satsuoni/DeDRM_tools/releases) (GitHub), v10.0.35 added support for Kindle 1.1.5634
- [Removing DRM from Kindle Ebooks in 2026](https://akitaonrails.com/en/2026/07/30/removing-drm-from-kindle-ebooks-in-2026/), AkitaOnRails, the most thorough walkthrough I found (its key-import step turned out not to be needed with this archiver)
- [KFX Input plugin](https://www.mobileread.com/forums/showthread.php?p=3594876), MobileRead (plugin documentation, including the From KFX toolbar action)
- [Why From KFX beats Calibre conversion for fixed-layout books](https://www.mobileread.com/forums/showthread.php?p=4449609), MobileRead
- [Kindle DRM FAQ](https://www.mobileread.com/forums/showpost.php?p=4426935), MobileRead community guide
- [store.rg-adguard.net](https://store.rg-adguard.net), Microsoft Store link generator
- [Amazon Kindle on the Microsoft Store](https://apps.microsoft.com/detail/9p8jq0jjstll) (product ID 9P8JQ0JJSTLL)
- [Parallels Desktop and Windows 11 on Arm](https://www.parallels.com/products/desktop/microsoft-authorized-solution-windows-11-arm/)
- [Calibre for macOS](https://calibre-ebook.com/download_osx)
