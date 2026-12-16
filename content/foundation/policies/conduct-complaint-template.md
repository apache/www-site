Title:     Code of Conduct Complaint Template
license: https://www.apache.org/licenses/LICENSE-2.0

## Filing a Code of Conduct Complaint

To file a Code of Conduct formal complaint, copy the template below into an
email, fill it out, and send it to
[conduct@apache.org](mailto:conduct@apache.org) for review. Your complaint
will be thoroughly reviewed, and we will get in touch within 48 hours to
discuss the next steps.

See the [Code of Conduct](/foundation/policies/conduct) and the
[enforcement process](/foundation/policies/conduct-report) for details.

<button type="button" id="copy-template">Click to copy the template</button>
<span id="copy-status" role="status" aria-live="polite"></span>

```
Code of Conduct Formal Complaint


PARTIES INVOLVED

Name of reporter*:
    ASF title:
    Email address:

Name of alleged offender:
    ASF title (if known):
    Email address (if known):

Are you willing to enter into mediation with the alleged offender? (yes or no)
    Mediation is optional, and choosing not to go forward with mediation
    will not affect the outcome of your report.


INCIDENT DETAILS

Date of the incident:

Location:
    (Example: specific mailing list or Slack channel; private messaging)

Is this behavior ongoing? (yes or no)

Type of violation alleged:
    (Refer to the "Our Standards" section of the current Code of Conduct:
    https://apache.org/foundation/policies/conduct
    Examples: trolling, harassment, derogatory language, etc.)


DESCRIPTION OF INCIDENT

Please provide your factual account of the incident in as much detail as
possible.




SUPPORTING EVIDENCE

Witnesses:
    Please provide name and contact information for anyone who witnessed this
    incident. If this incident occurred on a public mailing list, move on to
    the next section.

    Name:
        Email address or contact method:

    Name:
        Email address or contact method:

Supporting evidence:
    Please list any supporting evidence you have, such as emails, screenshots,
    or messages. Then, please attach any supporting evidence to this email, or
    paste it into this section of the form.


ACKNOWLEDGMENT AND SIGNATURE

I certify that all information provided in this form is true and accurate, to
the best of my knowledge and belief.

Signature:
    (type your name here)

* You can choose to file anonymously, and the case will still be reviewed to
  the best of our ability without identifying information. However, please be
  advised that a lack of identifying information will make it more difficult
  to examine the case, and we will not be able to update you on the status of
  your report.
```

<script>
(function () {
  var button = document.getElementById('copy-template');
  var status = document.getElementById('copy-status');
  var block = document.querySelector('pre');
  if (!button || !block) { return; }
  button.addEventListener('click', function () {
    var text = block.innerText;
    var done = function () { status.textContent = ' Copied.'; };
    var fail = function () { status.textContent = ' Copy failed. Select the text and copy it by hand.'; };
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(done, fail);
    } else {
      var range = document.createRange();
      range.selectNodeContents(block);
      var sel = window.getSelection();
      sel.removeAllRanges();
      sel.addRange(range);
      try { document.execCommand('copy') ? done() : fail(); } catch (e) { fail(); }
      sel.removeAllRanges();
    }
  });
})();
</script>
