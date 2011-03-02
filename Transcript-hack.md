When you save a transcript in Quixe, it goes into a browser storage file (essentially a giant cookie). There's currently no nice way to get it out. However, here's a not-very-nice way.

You'll have to open a Javascript error console in your browser, while viewing the same web site that you played the game on. Then type:

    Dialog.open(false, "transcript", '', function(bargle){console.log(Dialog.file_read(bargle).map(function(a) { return String.fromCharCode(a); }).join(''))});
