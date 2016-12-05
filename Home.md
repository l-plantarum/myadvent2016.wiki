適当な階層からページを3階層ほどぶっこぬく
`
wget -r -A html -l 3 http://xxxxx.co.jp/sl/industry.html
`
コメントの削除、scriptタグで囲んだ内容削除、タグの削除
`
find . -type f -exec sed '/<!--/,/-->/d;/<script>/,/<\/script>/d;s/<[^>]*>//g;s/<\/[a-z]*>//g' {} \; > nes2.txt
`

なんか結果が異様に大きくなる。タグの削除だけより大きい
