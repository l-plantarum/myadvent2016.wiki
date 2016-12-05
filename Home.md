
`
wget -r -A html -l 3 http://xxxxx.co.jp/sl/industry.html
`
`
find . -type f -exec sed '/<!--/,/-->/d;/<script>/,/<\/script>/d;s/<[^>]*>//g;s/<\/[a-z]*>//g' {} \; > nes2.txt
`

