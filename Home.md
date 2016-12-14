適当な階層からページを3階層ほどぶっこぬく
`
wget -r -A html -l 3 http://xxxxx.co.jp/sl/industry.html
`
コメントの削除、scriptタグで囲んだ内容削除、タグの削除
`
find . -type f -exec sed '/<!--/,/-->/d;/<script>/,/<\/script>/d;s/<[^>]*>//g;s/<\/[a-z]*>//g' {} \; > nes2.txt
`

なんか結果が異様に大きくなる。タグの削除だけより大きい

http://taku910.github.io/mecab/#download

grep -lr utf-8 | xargs sed '/<!--/,/-->/d;/<script>/,/<\/script>/d;s/<[^>]*>//g;s/<\/[a-z]*>//g' | iconv -f UTF8 -t SJIS > contents.txt

grep -lr utf-8 | xargs -I{} sed '1,/<main class="nf-main">/d;/<!--\/.nf-main --><\/main>/,$d;s/<[^>]*>//g;s/<\/[a-z]*>//g' {} | iconv -f UTF8 -t SJIS > contents.txt

iconvがひっかかる。もうVisual Studio CodeでSJIS変換

R
freq<-RMeCabFreq("contents.txt")
freq2<-freq[order(freq$Freq,decreasing=TRUE),]
head(freq2)
    Term Info1  Info2  Freq
308   の  助詞 連体化 14320
70    、  記号   読点 12945
233   を  助詞 格助詞 10856
553 する  動詞   自立  9634
67    。  記号   句点  8958
197   に  助詞 格助詞  6455


consumerKey <- "xxxx"
consumerSecret <- "xxxx"
accessToken <- "xxxx"
accessSecret <- "xxxx"

setup_twitter_oauth(consumerKey, consumerSecret, accessToken, accessSecret)


x2<-searchTwitter("サンタピカチュウ ピカチュウサンタ", n = 1000, lang="ja")
y2<-twListToDF(x2)
subset(y2,longitude!="<NA>")

x<-searchTwitter("%23HolidayPikachu", n = 2500, lang="ja")
y<-twListToDF(x)
z<-subset(y,longitude!="<NA>",c("longitude","latitude"))

library(RgoogleMaps)

map = GetMap(c(lat = 35, lon = 135), # 地図の中心点を指定。緯度経度
             zoom=6, # 地図の倍率指定
             sensor="false", 
             hl="ja" # 地図表示の言語を指定。
             )

PlotOnStaticMap(map) # 地図の描画

PlotOnStaticMap(map,
                lat=34.3916722,  # 点を重ねる緯度
                lon=132.4701546, # 点を重ねる経度
                pch=19, 
                cex=2,
                col = rgb(0, 0, 1, alpha=1),
                add=TRUE # 描画済の地図に点を重ねるオプションを有効化
                )
PlotOnStaticMap(map,
                lat=35.353333,  # 点を重ねる緯度
                lon=139.53111111, # 点を重ねる経度
                pch=19, 
                cex=2,
                col = rgb(0, 0, 1, alpha=1),
                add=TRUE # 描画済の地図に点を重ねるオプションを有効化
                )
PlotOnStaticMap(map,
                lat=35.5324189,  # 点を重ねる緯度
                lon=139.7320052, # 点を重ねる経度
                pch=19, 
                cex=2,
                col = rgb(0, 0, 1, alpha=1),
                add=TRUE # 描画済の地図に点を重ねるオプションを有効化
                )
PlotOnStaticMap(map,
                lat=35.67265791,  # 点を重ねる緯度
                lon=139.73654505, # 点を重ねる経度
                pch=19, 
                cex=2,
                col = rgb(0, 0, 1, alpha=1),
                add=TRUE # 描画済の地図に点を重ねるオプションを有効化
                )
PlotOnStaticMap(map,
                lat=34.8308494,  # 点を重ねる緯度
                lon=135.4122721, # 点を重ねる経度
                pch=19, 
                cex=2,
                col = rgb(0, 0, 1, alpha=1),
                add=TRUE # 描画済の地図に点を重ねるオプションを有効化
                )



