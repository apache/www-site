Title: ASF CLA FAQ
license: https://www.apache.org/licenses/LICENSE-2.0



This page answers common queries that we receive about our contribution agreements. 

* For general licensing information, see our [License Agreements page](/licenses/contributor-agreements.html)
* For other licensing questions, see our [Licensing FAQ](../foundation/license-faq.html).
* For non-licensing questions, see our [General FAQ](/foundation/preFAQ.html).

<h1 id="frequent-questions-about-asf-contribution-agreements">Frequent questions about ASF contribution agreements<a class="headerlink" href="#frequent-questions-about-asf-contribution-agreements" title="Permanent link">&para;</a></h1>

1.  [May I re-use (and modify) the ASF Contributor License Agreements
(CLAs) for my own purposes?](#CLA-Usage) 

1.  [What is the scope of patent grants made to the ASF?](#PatentScope) 

1.  [Are contributors' employers required to sign a CCLA?](#cclas-not-required)

1.  [How do I use a PDF form filler with the license document?](#printer)

1.  [How do I upload my public key?](#upload-key)

1. [Can I use a shared github account or a shared email account on an ICLA?](#shared-account)

If none of the above addresses your query, please check the [resources at
the bottom of this page](#resources) for general information.

## Answers {#answers}

### May I re-use (and modify) the ASF Contributor License Agreements (CLAs) for my own purposes?  {#CLA-Usage}

Yes, you may re-use and modify them. You just can't hold the ASF
legally responsible if these documents are not exactly what you intend them
to be. We recommend that you obtain your own legal advice so you know
exactly what you are getting yourself into.

And if you do adapt these agreements for your purposes, make
sure that the phrase 'Apache Software Foundation' and any confusingly
similar references or parts that specifically refer to the Apache
organisation do not appear in your version of the agreements (except to
note that your version is derived and differs from the original provided by
the ASF).


### What is the scope of patent grants made to the ASF?  {#PatentScope}
<style>
  dl dt  {float: left}
  dl dd  {margin-left: 3em}
</style>

This is a four part question:

<dl>
  <dt>Q1:</dt>
  <dd>If I own a patent and contribute to a Work, and, at the time my
     contribution is included in that Work, none of my patent's claims are
     subject to Apache's Grant of Patent License, is there a way any of
     those claims would later become subject to the Grant of Patent License
     solely due to subsequent contributions by other parties who are not
     licensees of that patent?
  </dd>
  <dt>A1:</dt>
  <dd>No.</dd>
  <dt>Q2:</dt>
  <dd>If at any time after my contribution, I am able to license other
     patent claims that would have been subject to Apache's Grant of Patent
     License if they were licenseable by me at the time of my contribution,
     do those other claims become subject to the Grant of Patent License?
  </dd>
  <dt>A2:</dt>
  <dd>Yes.</dd>
  <dt>Q3:</dt>
  <dd>If I own or control a licensable patent and contribute code to a
     specific Apache product, which of my patent claims are subject to
     Apache's Grant of Patent License?
  </dd>
  <dt>A3:</dt>
  <dd>The only patent claims that are licensed to the ASF are those you own
     or have the right to license that read on your contribution or on the
     combination of your contribution with the specific Apache product to
     which you contributed as it existed at the time of your contribution.
     No additional patent claims become licensed as a result of subsequent
     combinations of your contribution with any other software. Note,
     however, that licensable patent claims include those that you acquire
     in the future, as long as they read on your original contribution as
     made at the original time. Once a patent claim is subject to Apache's
     Grant of Patent License, it is licensed under the terms of that Grant
     to the ASF and to recipients of any software distributed by the ASF
     for any Apache software product whatsoever.
  </dd>
  <dt>Q4:</dt>
  <dd>What is an Apache product?</dt>
  <dt>A4:</dt>
  <dd>An Apache product is a body of software being developed by the ASF
     that the ASF intends to both alter and to publish as a separate line
     of releases.
  </dd>
</dl>

### Are contributors' employers required to sign a CCLA?  {#cclas-not-required}

Only if their employment situation necessitates that a CCLA be signed.
See section 4 of the ICLA for details.

Committers must sign an ICLA.  They make an individual claim that the code that
they contribute is theirs to license.  Reviewing their ICLA against their
employer's ownership interests, applicable state and national law, and specific
aspects of their employment contract and business policies will reveal that
they can or cannot make that claim regarding any particular commit to whichever
particular project they are committing in.

The CCLA is a backup document that the committer/ICLA signer may use to 
eliminate all of the ambiguity between conflicting laws, contracts,
policies and job assignments.  We've never required it. Many committers
are confident of their individual representations under the ICLA, many other
committers find it reassuring that their company has backed up their own
ICLA with this umbrella document.

It is the ICLA signatory's call if it is required, but it isn't exactly an easy
call for many committers employed in the IT/Software industry.

Finally, see section 8 of the ICLA, which requires signers to notify the
Foundation when their status changes in ways that may require this to
be reassessed.

### How do I use a PDF form filler with the license document?  {#printer}

ICLA, CCLA, SGA, and Member license documents are PDF forms with entry form fields.
There is also space for a signature which must not be typed.
Using a PDF form filler will allow the submitter to fill and sign the forms without printing them.
Many browsers can now fill PDF forms directly, otherwise you will need to use a different tool.
The precise steps needed depend on the operating system and tools used by the submitter.

**Overview of process**

1. Use your browser to navigate to the appropriate [PDF form found here](/licenses/contributor-agreements.html).
2. Fill the form with your browser or download the file and open the file with a form filler (details below).
3. Save the updated file.
4. Open the email client and create a message to [secretary@apache.org](mailto:secretary@apache.org),
   attach the completed form (plus detached digital signature if used) and send it to secretary only.
5. Keep the completed form for your records.

***Firefox, Google Chrome, Microsoft Edge, Opera***

Use the keyboard to fill in all the fields apart from the signature.
For the signature, click on the "**Draw**" button.
Use your mouse or keypad to draw your signature after 'Sign here:'

***Safari / Apple Preview***

Safari does not support form filling, so you will need to download the file and use Preview.
For the signature, use the **Tools-Annotate-Signature** function to create a signature.
This can then be added to the form and moved into the correct location.

**Android users** need a third-party tool to fill and attach a signature.

First, install a PDF tool such as **Adobe Acrobat**.
These instructions may differ somewhat if you are not using Adobe Acrobat.
For the signature, use the **Edit** function and choose **Fill & Sign** to attach a signature. 

### How do I upload my public key?  {#upload-key}

Upload your public key to one of the shared public key repositories:
- [Ubuntu key server](https://keyserver.ubuntu.com)
- [OpenGPG key server](https://keys.openpgp.org).

### Can I use a shared github account or a shared email account on an ICLA? {#shared-account}

No. Information on an ICLA must be owned by an individual and not shared with any other person. 
Individual email addresses related to an employer are accepted but 
personal non-employer email addresses are preferred, 
e.g. thomasj@gmail.com is preferred over thomasj@corporate.com.

## Another place to look  {#resources}

If you have questions about The Apache Software Foundation, its projects,
or its software, we recommend the following link for more information or
assistance:

- The Foundation pre-FAQ: [Contact Apache FAQ](/foundation/preFAQ.html) 

If you have a specific question about the Apache license or
distribution of Apache software that this page has not answered, [contact the Legal Affairs Committee](/legal/).
