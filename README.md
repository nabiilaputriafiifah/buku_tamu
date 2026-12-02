# Campus Guestbook

Practical assignment for Basic Web Programming

- Name : Nabiila Putri Afiifah
- Student ID : A12.2025.07361
- Class : A12.6301
- Course : Basic Web Programming


## About the Project

A simple guestbook. The user fills in a name, an email, and a message, then clicks **Kirim** (Send). PHP checks the input on the server. If the input is correct, it is shown again on a result page. If not, a list of things to fix is shown.

Data is **not saved** and no email is **sent**. The result page only displays what was typed.

## Folder Contents

| File | Purpose |
|---|---|
| `index.php` | The form page (name, email, message, Send button) |
| `style.css` | Page styling |
| `latihan.php` | Basic PHP practice (variables and if) |
| `proses.php` | Receives the form data, checks it, and shows the result |
| `cek-lingkungan.php` | Helper tool to check the PHP version and mbstring |

## Input Rules

The rules are checked after the spaces at the edges are removed (`trim`).

| Field | Rule |
|---|---|
| Name | Required, at most 80 characters |
| Email | Must be a valid format, at most 120 characters |
| Message | Required, at most 500 characters |

### Week 9: Form

```
//W9-01
//title     : name left empty
//purpose   : find out whether the browser blocks the form when the name is empty
//result    : the form is not sent, the browser asks for the name field to be filled in
```

```
//W9-02
//title     : email filled with "rani" (no @)
//purpose   : find out what type="email" does
//result    : the form is not sent, the browser says the email format is wrong
```

```
//W9-03
//title     : click the Name, Email, and Message labels
//purpose   : find out what "for" on a label and "id" on an input do
//result    : the cursor moves to the matching field, because for and id match
```

```
//W9-04
//title     : press Tab until the Send button
//purpose   : check the keyboard focus order
//result    : focus moves in order and the focus outline is visible
```

```
//W9-05
//title     : screen width reduced to about 360 px
//purpose   : check how the page looks on a phone screen
//result    : all fields still fit, no horizontal scrolling
```

### Week 10: PHP

```
//W10-01
//title     : variables and if practice (jumlah=1, status=aktif)
//purpose   : find out how PHP shows a variable and picks a branch
//result    : "Jumlah pesan: 1" (Message count: 1) and "Form siap" (Form ready) appear
```

```
//W10-02
//title     : jumlah changed to 3
//purpose   : find out whether the shown number changes too
//result    : "Jumlah pesan: 3" appears, "Form siap" stays the same
```

```
//W10-03
//title     : status changed to "tutup"
//purpose   : find out that the else branch runs
//result    : "Jumlah pesan: 3" and "Form ditutup" (Form closed) appear
              because "tutup" is not equal to "aktif", so PHP goes to else
```

Extra experiments (these have no ID in the module):

```
//title     : semicolon deleted on purpose
//purpose   : see an example of a PHP error message
//result    : a parse error appears, after the semicolon is put back the page works again
```

```
//title     : send the form to the temporary proses.php
//purpose   : make sure the form's destination address is correct
//result    : the browser goes to proses.php and shows "Halaman penerima sudah terbuka"
              (Receiver page is open), the name is not shown yet because $_POST is not read
```

```
//title     : cek-lingkungan.php
//purpose   : make sure mbstring is active for the Week 12 validation
//result    : PHP version 8.2.4, mbstring available
```

### Week 11: Reading the Form Data

```
//W11-01
//title     : name "Rani"
//purpose   : check that PHP can read the submitted name
//result    : "Nama: Rani" (Name: Rani) appears
```

```
//W11-02
//title     : name with spaces before and after
//purpose   : find out what trim() does
//result    : the spaces at the edges are removed, "Nama: Rani" appears
```

```
//W11-03
//title     : open proses.php directly from the address bar
//purpose   : find out what happens when the page is not opened through the form
//result    : rejected with status 405 and the message
              "Gunakan form untuk mengirim data." (Use the form to send data.)
```

```
//W11-04
//title     : input prediction
//purpose   : find out how name="nama" and name="nama_lengkap" differ
//result    : when name=nama, the entered data appears
              if name is changed to nama_lengkap, the name output is empty
```

```
//W11-05
//title     : message "Halo kampus"
//purpose   : check that all three inputs are shown
//result    : the name, email, and message appear as typed
```

```
//W11-06
//title     : message <b>Halo</b>
//purpose   : find out what htmlspecialchars() does
//result    : the text <b>Halo</b> appears as it is, it does not turn bold
```

```
//W11-07
//title     : message with two lines
//purpose   : check that the line break is kept
//result    : the message stays on two lines, because the .pesan class uses white-space: pre-wrap
```

```
//W11-08
//title     : open proses.php again from the address bar
//purpose   : make sure GET is still rejected
//result    : still rejected with status 405
```

### Week 12: Validation

To test the server, the browser's own checks were turned off for a while with `novalidate` on the form and by removing `maxlength`. Everything was put back after the tests.

```
//W12-01
//title     : normal submission (Rani, rani@example.com, Halo kampus)
//purpose   : make sure correct data is accepted
//result    : "Data berhasil diterima" (Data received) appears, the name, email, and message are shown as typed
```

```
//W12-02
//title     : name is only one space, other fields valid
//purpose   : find out that a name that is empty after trim is rejected
//result    : "Periksa kembali isian" (Check your input again) appears with one message:
              "Nama wajib diisi, maksimal 80 karakter." (Name is required, at most 80 characters.)
```

```
//W12-03
//title     : email "rani@", other fields valid
//purpose   : find out that an email with a wrong format is rejected
//result    : one message appears: "Email belum valid atau terlalu panjang."
              (Email is not valid or too long.)
```

```
//W12-04
//title     : message is only one space, other fields valid
//purpose   : find out that a message that is empty after trim is rejected
//result    : one message appears: "Pesan wajib diisi, maksimal 500 karakter."
              (Message is required, at most 500 characters.)
```

```
//W12-05 (80 letters)
//title     : name of 80 letter A
//purpose   : check the longest name that is still allowed
//result    : "Data berhasil diterima" appears
```

```
//W12-05 (81 letters)
//title     : name of 81 letter A
//purpose   : check a name that is over the limit
//result    : rejected, "Nama wajib diisi, maksimal 80 karakter." appears
```

```
//W12-06 (500 letters)
//title     : message of 500 letter A
//purpose   : check the longest message that is still allowed
//result    : "Data berhasil diterima" appears
```

```
//W12-06 (501 letters)
//title     : message of 501 letter A
//purpose   : check a message that is over the limit
//result    : rejected, "Pesan wajib diisi, maksimal 500 karakter." appears
```

```
//W12-07 (120 characters)
//title     : email of 120 characters (60 letter a + @ + 55 letter b + .com)
//purpose   : check the longest email that is still allowed
//result    : "Data berhasil diterima" appears
```

```
//W12-07 (121 characters)
//title     : email of 121 characters (domain label gets one more letter b)
//purpose   : check an email that is over the limit
//result    : rejected, "Email belum valid atau terlalu panjang." appears
```

```
//W12-08
//title     : message <b>Halo</b>
//purpose   : make sure HTML tags are not run
//result    : the text <b>Halo</b> appears as it is, it does not turn bold
```

```
//W12-09
//title     : open proses.php directly from the address bar
//purpose   : make sure GET is still rejected
//result    : rejected, "Gunakan form untuk mengirim data." appears
```

Extra experiments (these have no ID in the module):

```
//title     : combined test (name is one space, email "rani@", message "Halo")
//purpose   : prove that the server rejects the data, not the browser
//result    : "Periksa kembali isian" appears with two messages (name and email)
              in the Web Inspector, Network tab, the status of proses.php is 422
```

```
//title     : put novalidate and maxlength back, then test again
//purpose   : make sure the browser checks are active again
//result    : an empty name is stopped by the browser with the bubble "Isi bidang ini" (Fill in this field)
              a pasted 81-letter name is cut to 80 letters by maxlength
              a normal submission still works
```

#### Problem and Fix

```
//symptom   : after novalidate was added, the page still showed "Data berhasil diterima"
//cause     : the name and email fields still held data from an earlier test
              (the browser refilled the form), it was not a code error
//check     : open the form from the address bar, then clear each field with Cmd+A
//result    : with name as one space and email "rani@", two fix messages appeared
```

## What I Learned

- `name` is the key of the data sent to PHP. `id` is only for labels and CSS.
- `trim()` removes spaces at the edges of a text. The "empty" check is done after trim.
- `htmlspecialchars()` makes HTML tags show up as plain text, so it is safer.
- `proses.php` only accepts POST. If it is opened normally, the result is 405.
- Browser checks (`required`, `maxlength`, `type="email"`) can be skipped, so the server must check the data itself.
- The server uses an `$errors` list. If the list has items, the status is 422 and the list of fixes is shown.
- `mb_strlen()` counts the length of a text, `filter_var()` checks the email format.

## Not Done Yet

- Saving data and sending email.
- The form is not refilled automatically when going back after a rejection.

## Final Output

- Repository link: [(https://github.com/nabiilaputriafiifah/buku_tamu)]