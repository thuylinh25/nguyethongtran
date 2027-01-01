---
name: music_video
description: >-
  Tạo video âm nhạc huyền sử cho kênh Nguyệt Hồng Trần từ lyric + audio hát: minh họa thủy mặc tối khớp lyric theo thứ tự, nàng áo đỏ không nhân vật nam, hiệu ứng đúng cảnh, subtitle lyric karaoke khớp audio, bản reel dọc dưới 3 phút và bản ngang full đủ ảnh, outro logo font ảnh bìa. Dùng khi Linh nói "làm video bài này", "tạo video âm nhạc", "làm reel/video cho kênh Nguyệt Hồng Trần", gửi lyric/audio và muốn dựng video, hoặc sửa hiệu ứng/subtitle/camera của video nhạc huyền sử.
---

# music-video — video âm nhạc Nguyệt Hồng Trần

**ROLE MODEL REEL: "Vọng Nguyệt Tam Sinh"** (Linh chốt 27/12 tối: "lấy tam sinh tam thế là role model, các video reel sau làm theo phong cách đó, không được sửa") — reel dọc `tam-sinh-reel-duoi-3-phut.mp4` (2:47) và bản ngang `tam-sinh-full-ngang-du-anh.mp4` là mẫu chuẩn khóa cứng: bố cục 4 cảnh thủy mặc xanh ngọc tối **gần như không màu, bão hòa thấp, tối trầm** (chỉ áo đỏ là điểm màu), nàng áo đỏ, camera dolly/arc pan, hiệu ứng đúng cảnh, subtitle karaoke vàng, outro avatar + chữ. Video sau chỉ thay nội dung bài/cảnh theo lyric, **không tự sửa phong cách/format**; thay đổi phong cách chỉ khi Linh ra lệnh rõ. **Hình cô gái giữ nguyên không thay đổi gì từ kiểu dáng, tóc, trang phục** như role model (dáng người, tóc dài tết bím, áo đỏ) ở mọi cảnh và mọi video sau (Linh chốt 27/12 tối). Ảnh chuẩn cô gái: `~/workspace/your_files/huyen-su-theme/nguyet-hong-tran/role-model-co-gai.png` (cô gái áo đỏ đứng trong khung cửa, trăng sao, chuông gió, chim đen) — dùng làm style/character reference khi vẽ cảnh mới. Chuẩn rút từ bài đầu "Vọng Nguyệt Tam Sinh" (26–27/12/2026). Kênh: **Nguyệt Hồng Trần** (huyền sử tình ca). Asset kênh: `~/workspace/your_files/huyen-su-theme/nguyet-hong-tran/` (ảnh bìa, avatar, `text-nguyet-hong-tran.png` chữ thư pháp tách từ bìa, mockup outro v2 đã duyệt). Renderer mẫu: `~/workspace/huyen-su-theme/render_*.py` (v5 hiệu ứng, `render_canh1_subtitle.py` subtitle, `render_full.py`, `render_reel.py`, `render_ngang_du.py`) — sửa từ renderer cũ, cấm viết pipeline mới không QA gate.

## Mặc định đã chốt với Linh (không hỏi lại)

- **Hai bản**: reel dọc 1080×1920 **dưới 3 phút** (cắt ghép đoạn hay nhất: intro ngắn → Verse 1 → Chorus → Final Chorus → Outro) và video ngang 1920×1080 **full bài** (hơn 5 phút nếu audio đủ dài). Cả hai có chuyển động camera, subtitle, outro logo.
- **Ảnh đủ khung, không khuyết, không cắt mất chi tiết**: bản ngang phải có ảnh ngang 16:9 riêng đầy đủ bố cục, cấm crop từ ảnh dọc làm mất trăng/chuông/hạc. Không dải mờ trên/dưới, không kéo dãn méo hình.
- **Nhân vật**: một nàng áo đỏ thẫm cổ trang, tóc tết dài, nhìn từ sau; **không vẽ nhân vật nam**; **không thay đổi trang phục** giữa các cảnh. Phong cách thủy mặc xanh ngọc tối (dark teal), bóng sâu, sương nhạt, trăng lớn, khoảng trống lớn.
- **Cảnh khớp lyric theo thứ tự**: chia bài thành 4 cảnh theo đoạn nhạc (Intro+Verse 1 → Pre-Chorus+Chorus → Interlude+Verse 2+Bridge → Final Chorus+Climax+Outro), minh họa chứa đúng hình ảnh lyric đoạn đó. Linh sẽ hỏi "có khớp lyric không" — audit thật trước khi giao.
- **Không text tiêu đề** trên/dưới khung hình; chỉ subtitle lyric và outro logo.

## Hiệu ứng — đúng cảnh, đúng vật lý (Linh đã sửa từng điểm)

- Cảnh nào có hoa đào mới cho hoa đào rơi, cảnh nào có lá thì dùng lá; **mặc định hiện tại: lá rơi nhỏ mọi cảnh, bỏ hoa đào** (Linh chốt 27/12). Hạt nhỏ ở kích thước xem thật (lá ~10–24px khổ dọc), rơi **thẳng từ trên xuống**, đung đưa/xoay/lật, không xoáy vòng tròn, không trộn hoa và lá trong một cảnh.
- **Chuông gió phải rung** đung đưa quanh điểm treo, nhưng **background sau chuông/mặt trăng không được thay đổi**: clean plate inpaint chỉ silhouette chuông + tua rua, sprite tách từ tranh gốc xoay ±~3°, tua rua lệch pha. Không làm sạch được thì giữ tĩnh và báo rõ, không giao trăng hỏng/tua rua ma.
- **Nước/mưa chỉ trên mặt nước**: gợn phản chiếu mask dưới đường phản chiếu, vòng gợn mưa chỉ trên mặt hồ, loại trừ cứng nhân vật/áo/cầu đá. Không bao giờ kéo dãn áo, mặt, thân người. **Mưa thưa** (khoảng một nửa mật độ "đẹp" mặc định).
- **Không thêm chim bay**; hạc/chim vẽ sẵn trong tranh giữ nguyên vị trí, không lùi xa/mờ/mất.
- Sương trôi từng lớp, sao nhấp nháy, sao băng mờ một lần được phép; hiệu ứng phải đúng thứ có trong tranh, không phủ hiệu ứng chung mọi cảnh. **Cấm lớp phủ mờ toàn khung** (Linh bắt lỗi mockup Lệ Hoa Vong Xuyên 27/12 tối: "ảnh đang bị một lớp phủ mờ", "làm lại như role model"): không phủ sương/haze/grain/vignette lên toàn khung làm ảnh đục mờ; ảnh phải **nét rõ như role model Vọng Nguyệt Tam Sinh**, sương chỉ là lớp trôi cục bộ trong tranh, mockup và render đều giữ độ nét cảnh gốc.

## Camera

Chuyển động như role model explainer-video: supersample, AFFINE subpixel BICUBIC, **không zoompan, không clamp tâm pan**, easing `0.15p + 0.85·smoothstep(p)`, luân phiên dolly in 1.00→1.15 / out 1.15→1.00 kèm arc pan theo slack của crop. Ảnh full khung mọi thời điểm, nhân vật/trăng/chuông/hạc luôn trong khung. Hiệu ứng bám tọa độ sau camera; subtitle cố định theo khung hình.

## Audio ↔ lyric — kiểm tra bắt buộc (Linh đã bắt lỗi "audio và lyric không khớp")

1. Transcribe audio (faster-whisper word timestamps, venv `~/workspace/huyen-su-theme/venv`) + đối chiếu waveform/năng lượng giọng; căn mốc từng dòng theo tiếng hát thật, không suy từ cấu trúc lyric.
2. Đối chiếu **chữ hát thật với lyric gốc** từng dòng: hát khác chữ/thiếu/thừa/lặp thì subtitle theo đúng tiếng hát, báo rõ chỗ khác.
3. Subtitle hiện đúng lúc bắt đầu hát dòng đó; karaoke sáng vàng theo từng tiếng. Đoạn ngân vocalise ("A... a...", "Ư... ư...") **không phải subtitle** — để trống intro/interlude/climax.
4. Cắt ghép reel: nối nhạc tại phách/đoạn nghỉ bằng crossfade, không cụt chữ, không giật phách; căn lại subtitle trên timeline reel đã cắt, không chỉ trừ mốc gốc.
5. Mốc chuyển cảnh khớp đoạn nhạc. Báo bảng kiểm tra: dòng, mốc hát thật, mốc subtitle, độ lệch sau sửa.
6. **ASR bắt buộc kèm `initial_prompt` = lyric của đúng đoạn đang chép** (bài học Hồng Y Vấn Thiên 31/12): faster-whisper không prompt ảo giác câu "subscribe" trên nhạc/hát, không dùng được. Chép theo chunk từng đoạn với prompt là lyric đoạn đó + word timestamp, đối chiếu năng lượng giọng. **Kiểm chứng đoạn cắt/đoạn nhạc đúng lyric định gắn trước khi gắn chữ, không suy cấu trúc**: đoạn 352–381s tưởng là Final Chorus hóa ra là Pre-Chorus 2 + Chorus lặp (Final thật 406,60–434,40, Bridge thì thầm 388–404,2), gắn chữ theo suy đoán sai toàn bộ 8 dòng. Prompt cũng có thể "echo" lyric lên đoạn ngân/instrumental — đoạn ngân để trống subtitle, chỉ gắn cue khi ASR + năng lượng giọng cùng chứng minh có chữ hát thật.

## Subtitle thiết kế đã duyệt

Noto Serif, chữ ivory chuyển vàng kim karaoke theo tiếng đã hát, hộp pill xanh đen mờ bo góc viền vàng mảnh, đường kẻ vàng + thoi trang trí phía trên, dải dưới an toàn không che nhân vật, dấu tiếng Việt đúng, fade in/out mượt.

## Outro logo (mockup v2 đã duyệt 27/12)

Cuối cả reel và video: avatar tròn kênh + chữ **Nguyệt Hồng Trần** serif nghiêng vàng đậm rõ như mockup outro v1 (`mockup-outro-doc.jpg`/`mockup-outro-ngang.jpg`) — Linh chốt 27/12 tối "chữ như này", thay chữ thư pháp ảnh bìa mảnh khó đọc; kèm đường kẻ vàng + chấm kim cương dưới chữ, fade in 3–5 giây cuối trên nền cảnh cuối làm mờ/tối nhẹ, hiện sau dòng lyric cuối, không che subtitle. Tính outro vào thời lượng reel (<180s).

## Ảnh bìa / avatar kênh

- Bìa YouTube 2560×1440: chữ + nhân vật + trăng phải nằm trọn trong vùng an toàn "Tất cả thiết bị" 1235×338 ở giữa; kiểm tra bằng crop thật + overlay khung trước khi giao. Không chữ phụ dưới tên kênh (Linh đã bỏ "Huyền sử tình ca").
- Avatar: emblem tròn nàng áo đỏ trước trăng, viền vàng, không chữ, an toàn khi cắt tròn.

## Bài đăng fanpage Nguyệt Hồng Trần

- Giọng **tự sự, tâm tình** ngôi thứ nhất, kèm ảnh minh họa mới đúng phong cách; không viết kiểu giới thiệu bài hát/kênh (Linh đã bác bản giới thiệu 27/12).
- Tag: `#NguyetHongTran #<TenBai> #HuyenSu #TamTinh` và tag rộng vừa phải; **không dùng #TinhCa, không dùng #CoTrang** (Linh chốt 27/12).

## Hai phong cách kênh — không trộn lẫn (Linh chốt 27/12/2026)

- **Nguyệt Hồng Trần** (huyền sử tình yêu): thủy mặc xanh ngọc tối, nàng áo đỏ một mình, trăng/sương/lá rơi, chuông gió rung, **có chuyển động camera**, subtitle lyric karaoke, outro logo Nguyệt Hồng Trần font ảnh bìa, bài fanpage tự sự tâm tình. **Thêm càng nhiều hiệu ứng càng tốt** (Linh chốt 27/12 tối, thay quy tắc "bỏ chim bay/bỏ hoa đào" trước đó): chim bay phải bay **hết khung hình, ra khỏi mép khung**, không biến mất giữa khung, không lùi xa nhỏ dần; cảnh có hoa thì **cánh hoa nhỏ rơi**, cảnh có lá thì lá rơi, rơi từ trên xuống, đúng vật trong tranh; kèm sương trôi, sao, gợn nước chỉ trên mặt nước, chuông rung nền nguyên, hạt sáng.
- **Tuệ Pháp** (Phật pháp/tụng chú): sáng ấm vàng bình minh, nhà sư áo nâu ngồi thiền/Đức Phật/hội chúng, chùa núi sương, mandala sen, **ảnh động không camera** (khung tĩnh, chỉ nắng/sương/chuông/mandala/hạt sáng chuyển động), subtitle thần chú căn theo tiếng tụng, trang nghiêm thanh tịnh. **Nếu cảnh có mây thì mây bay lững lờ chậm** (Linh chốt 27/12 tối). Ví dụ: video Chú Lăng Nghiêm theo ảnh mẫu nhà sư đón bình minh Linh gửi 27/12.

## QA gate trên file cuối (chặn giao nếu fail)

- ffprobe đúng khổ/fps/thời lượng (reel <180s); loudness −14 đến −12 LUFS, true peak ≤ −1dB; blackdetect không đoạn đen.
- **QA thời lượng audio + loudness đuôi (bài học Tam Sinh Bất Phụ 01/01/2027, Linh bắt "đoạn cuối bị mất audio?"):** ffprobe thời lượng **audio stream** phải bằng thời lượng video (±0,5s) trên mọi file gốc/Facebook/YouTube/preview, không chỉ thời lượng container; đo loudness/mean-max từng 5 giây của **30 giây cuối** so với audio nguồn. Loudnorm có thể cắt âm thầm đuôi audio (Tam Sinh: audio chỉ 308,96s trong video 337,03s, mất 28s cuối dù nhạc/hát đuôi nguồn còn rõ) — khi loudnorm phải bọc `apad` + `atrim` đúng độ dài đích và kiểm lại wav trung gian. Audio ngắn hơn video hoặc đuôi câm/bất thường so nguồn là **fail, chặn hẹn/đăng**, sửa và QA lại toàn bộ file tải lên.
- Xem trực tiếp khung đầu/giữa/cuối mỗi cảnh + khung nhiều mốc subtitle ở kích thước xem thật: ảnh đủ không khuyết/cắt, camera mượt không rung, nhân vật không bị cắt, subtitle đúng dấu/khớp audio/không cue ngâm/không che nhân vật, outro đúng mockup.
- Crop vùng chuông/trăng nhiều thời điểm: chuông rung thật, nền nguyên, không tua rua ma. Vùng áo cảnh nước/mưa: không gợn trên áo, áo không méo.
- Sửa đúng lỗi Linh chỉ, giữ nguyên phần còn lại; báo trung thực điểm nào không làm sạch được. Mockup trước khi render khi đổi phong cách/outro; Linh duyệt mockup rồi mới áp.

## Ảnh bìa video Nguyệt Hồng Trần (Linh chốt 27/12 tối, mẫu "Nguyệt Vấn Hồng Trần")
Bìa ngang 16:9: tên bài chữ thư pháp vàng lớn xếp dọc nửa trái trên nền tối, cô gái role model nhỏ bên phải trước trăng lớn/biển mây, dòng nhỏ "Nguyệt Hồng Trần" dưới tên bài. Tông gần không màu, chỉ áo đỏ + chữ vàng là điểm sáng, chữ đọc rõ ở kích thước nhỏ.

## Bài học 27/12/2026 tối (Linh hỏi "chúng ta đã học được gì đáng dùng lại")
- Role model khóa cứng: bài chuẩn đầu tiên là mẫu, bài sau chỉ thay nội dung, không tự sửa phong cách; cô gái giữ nguyên dáng/tóc/trang phục, dùng ảnh chuẩn làm character reference mọi cảnh.
- Cảnh gần không màu, tối trầm, chỉ áo đỏ (+ hoa đỏ của bài) là điểm màu; ảnh phải nét rõ, cấm lớp phủ sương/haze/grain mờ toàn khung — sương chỉ trôi cục bộ.
- Hiệu ứng đúng vật lý và đúng cảnh: chim/hạc bay hết khung ra khỏi mép, không biến mất giữa khung; hoa rơi nơi có hoa, lá rơi nơi có lá, rơi trên xuống; gợn/vòng mưa chỉ trên mặt nước, không kéo áo; chuông rung nền nguyên; bóng phản chiếu dưới nước phải lật ngược đúng tư thế, không thành người đứng.
- Mockup duyệt trước render, tách từng ảnh riêng; sai nhân vật/màu/bóng thì vẽ lại cảnh đó, không render tiếp.
- Subtitle karaoke căn audio thật từng tiếng, kiểm chứng chữ hát khớp lyric, không cue ngâm; audio không chép được lời thì xin lyric gốc, không bịa.
- Bìa ngang + bìa reel thư pháp vàng lớn tên bài, cô gái nhỏ trước trăng; outro chữ serif nghiêng vàng đậm rõ.
- Đăng xong kiểm chứng live, gắn Related reel->video ngang; kênh mới cần xác minh tính năng nâng cao mới gắn được Related.

## Role model hình ảnh mới (Linh chốt 27/12 tối)
Hình ảnh bài **Lệ Hoa Vong Xuyên** bản sắc nét là role model hình ảnh hiện hành, supersede tông ảnh Vọng Nguyệt Tam Sinh: cảnh nét rõ chi tiết, tối trầm gần không màu, đỏ áo + đỏ bỉ ngạn là điểm màu, phản chiếu nước đúng vật lý. Bộ cảnh chuẩn: ~/workspace/your_files/huyen-su-theme/le-hoa-vong-xuyen/scenes-net/ (cảnh 1,2,4) + scenes/media-generation-use-the-first-image-as-exact-c-0-11b9cdb0-bec5-4b93-b651-e9ebfd499973.webp (cảnh 3). Video sau vẽ cảnh nét như bộ này, cô gái vẫn giữ nguyên dáng/tóc/trang phục.
- Vùng an toàn subtitle reel: hộp subtitle phải nằm trên vùng tên kênh/tiêu đề/nút của YouTube Shorts và Facebook (kết thúc trên ~78% chiều cao khung, tránh cột nút phải), QA bằng khung mô phỏng giao diện Shorts trước khi giao.
- Mô tả giới thiệu mọi video: câu hook tên bài, 2-3 câu tâm tình, đoạn lyric hay nhất, dòng mời nghe bản đầy đủ (reel), giới thiệu kênh 1 dòng (ngang), hashtag cuối, không #TinhCa/#CoTrang.
- Subtitle reel không che nhân vật: bố cục cảnh để cô gái ở nửa trên/giữa, hộp subtitle ở dải tiền cảnh dưới (khoảng 76-81% chiều cao, trên tên kênh Shorts), chỉ chạm gấu váy/mặt đất, không che thân/mặt; QA từng cảnh.
- Chim/hạc bay: to, rõ nét, bay chậm, vỗ cánh chậm, bay hết khung ra khỏi mép.

## Bài học bổ sung 27/12 đêm
- Subtitle reel hai ràng buộc cùng lúc: trên giao diện Shorts (tên kênh/tiêu đề/cột nút) và không che thân/mặt nhân vật -> dải tiền cảnh dưới 76-81%, bố cục cảnh cô gái phía trên, QA mô phỏng Shorts từng cảnh. Để trên che trăng, Linh chốt để dưới.
- Chuông rung phải QA crop phóng to hai cực rung: bóng đen/vệt inpaint sau chuông là lỗi, không sạch thì chuông tĩnh.
- Chim/hạc to rõ nét, bay chậm, hết khung.
- Ảnh bìa + giới thiệu cho mọi video kể cả bài đã đăng; bìa thư pháp vàng tên bài, giới thiệu tâm tình + lyric hay + hashtag.
- Role model hình ảnh hiện hành là bộ cảnh sắc nét Lệ Hoa Vong Xuyên; phản chiếu nước lật ngược đúng tư thế.
- Gói hiệu ứng bổ sung (Linh duyệt 27/12 đêm): đom đóm/hạt sáng vàng bay chậm, quầng trăng thở nhẹ + mây qua trăng, sương dải trôi cục bộ, cánh hoa chạm nước gợn vòng + hoa trôi dòng, gió tà áo/dải lụa/tóc nhẹ, sao băng chậm, đèn lồng xa nhấp nháy phản chiếu hồ, bình minh sáng dần. Tất cả đúng cảnh/vật lý, không phủ mờ.
- Role model cô gái hiện hành (Linh chốt 27/12 đêm): cô gái cảnh 4 Lệ Hoa Vong Xuyên, áo đỏ dài quét đất, tóc tết bím dài giữa lưng, đứng quay lưng khung cửa biển mây. Mọi cảnh mới dùng đúng hình này làm character reference.
- Không hiển thị nét mặt cô gái, kể cả nét nghiêng/profile: chỉ quay lưng hoặc khuất mặt hoàn toàn mọi cảnh/bìa.
- Không hiển thị nét mặt cô gái, kể cả nét nghiêng/profile: mọi cảnh và bìa quay lưng hoặc khuất mặt hoàn toàn, QA từng cảnh trước render.
- Lần sau bỏ chim bay (Linh 27/12 đêm, supersede chim to/bay hết khung). Chuông phải đung đưa mà không làm hỏng cảnh background đằng sau: clean-plate sạch tuyệt đối, QA crop hai cực, không bóng đen/vệt.
- Chốt 27/12 đêm (supersede chim bay): bỏ chim bay; chuông phải đung đưa mà không làm hỏng background đằng sau, QA crop hai cực rung.
- Từ 28/12: mặt trăng to lên làm điểm nhấn; bỏ hiệu ứng đom đóm/hạt sáng vàng; chuông rung phải sạch bóng phía sau và dây treo + tua rua rung cùng chuông đúng vật lý (không chuông rung dây đứng yên); thêm mây lãng đãng trôi chậm.
- Cấm quầng trăng vòng đồng tâm nhân tạo: trăng to, sáng tự nhiên, mây lãng đãng trôi qua, không vòng tròn/vân sóng quanh trăng. QA khung trăng phóng to.
- Cánh hoa/lá rơi phải rõ hình dáng ở kích thước xem thật (cánh khuyết đầu, lá có gân), không thành chấm tròn; QA crop.
- Subtitle khóa khung hình, QA tại cực camera pan/dolly không che thân.

## Bài học 28/12
- Hiệu ứng phải đúng vật lý và không gian: mưa ngoài trời không trong hiên, chuông kèm dây/tua rua nét không bóng/mờ, sao băng hết khung, hoa/lá rõ hình không chấm tròn, trăng to tự nhiên cấm vòng đồng tâm, mây trôi lãng đãng, bỏ chim bay, bỏ đom đóm.
- Subtitle QA tại cực camera, khóa khung hình, không che thân.
- Hai bài trùng lyric phải cảnh báo và xin lyric/audio riêng, không dùng trùng.
- QA xem khung thật kích thước điện thoại như Linh, lỗi hiệu ứng nhỏ vẫn là lỗi.

## QA gate bắt buộc trước giao (Linh 28/12)
Check từng mục trên file cuối, fail là sửa render lại, không giao:
1 Cô gái đúng role model, quay lưng, không mặt/profile, trang phục/tóc không đổi, không nam.
2 Sắc nét, không phủ mờ, gần không màu, áo đỏ điểm màu.
3 Trăng to tự nhiên, không vòng đồng tâm; mây trôi lãng đãng.
4 Không chim bay, không đom đóm.
5 Chuông nét, dây+tua rua rung cùng, không bóng/mờ/vệt background.
6 Mưa thưa chỉ ngoài trời, không trong hiên/trên áo; gợn nước chỉ mặt nước, phản chiếu đúng tư thế.
7 Hoa/lá rõ hình, đúng cảnh, rơi trên xuống, không chấm tròn.
8 Sao băng hết khung; không vệt ngang trên áo; hiệu ứng đúng vật lý.
9 Subtitle khóa khung, dưới tiền cảnh, cực camera không che thân, trên giao diện Shorts, karaoke khớp audio, không cue ngâm, chữ đúng dấu.
10 Bìa đúng dấu tên bài; outro vàng đậm; nối/kết fade êm không cụt; cảnh ngang đủ ảnh; blackdetect/loudness.

## Bài học 28/12 sáng
- Gate có bằng chứng khung + đo tọa độ subtitle, hộp co theo text, căn giữa vùng an toàn.
- Hiệu ứng đúng vật trong tranh: cây không hoa không cánh hoa; hoa nhỏ thưa; chuông đúng tỉ lệ, không mất cảnh; sao lấp lánh.
- Camera nhìn thấy chuyển động, đo frame-diff.
- File giao chat preview <45MB, gốc giữ đăng.
- Review hết từng cảnh trước giao.
- Chuông chỉ dưới mái thật, không lơ lửng; hoa/mưa chỉ ngoài trời; sao chổi chậm, cảnh dài đi nửa khung khuất sau núi; subtitle hiện mọi đoạn hát.
- Bỏ hiệu ứng gợn nước (Linh 28/12), mặt nước tĩnh phản chiếu tranh gốc.
- Cảnh có cây có lá rơi nhỏ thưa; cây hoa cánh hoa nhỏ thưa.

## Quy trình không lặp lỗi đã báo
Trước giao: lập danh sách mọi lỗi Linh đã báo trong bài + bài trước, kiểm từng lỗi trên file cuối bằng khung/crop/đo tọa độ, ghi pass/fail. Còn một lỗi lặp lại là không giao, sửa render lại. Không báo pass khi chưa xem bằng chứng.
- Từ 28/12 trưa: bỏ hiệu ứng sao lấp lánh/sao băng/sao chổi thêm vào; sao vẽ sẵn trong tranh giữ tĩnh.
- Đoạn hát khác lyric: chép đúng chữ nghe được, không bỏ trống subtitle.
- Chuông QA vệt clean-plate cả vùng trời/cột, hai cực rung.
- Subtitle một cỡ chữ to cố định, không lúc to lúc nhỏ; câu dài xuống dòng.
- Bỏ hiệu ứng rung chuông (Linh 28/12 chiều), chuông tĩnh như tranh gốc.
- Ảnh có mưa thì làm hiệu ứng mưa thưa ngoài trời + gợn hồ; chuông kích cỡ phù hợp tinh tế.
- Subtitle phải đặt theo vị trí cô gái từng cảnh + cực camera: cảnh cô gái thấp (hồ/sông) dời hộp chữ lên mặt nước phía trên đầu, không che đầu/thân/gấu váy; cảnh mưa phải thấy mưa thật ngoài hiên + gợn hồ; lá rơi vẽ dáng lá nhọn rõ gân/cuống đủ lớn ở kích thước điện thoại, phân biệt cánh hoa.
- **Lá/cánh hoa như Vọng Nguyệt role model (Linh 28/12 tối: "lá to quá", "tham khảo lá hoa video trước", "lá như Vọng Nguyệt"):** lá rơi khổ dọc dài ~10–24px như renderer Vọng Nguyệt (`render_tam_sinh_video_v5.make_petals`), cánh hoa cùng cỡ nhỏ đó; rõ dáng lá nhọn/gân/cuống và cánh hoa ở kích thước điện thoại nhưng **cấm lá/cánh hoa 46–62px** kiểu Một Kiếp Nhân Sinh v2. QA crop so trực tiếp khung Vọng Nguyệt trước khi giao.
- **Chuông chuyển động như Vọng Nguyệt (Linh 28/12 tối, supersede "bỏ hiệu ứng rung chuông" 28/12 chiều):** chuông dưới mái đung đưa quanh điểm treo góc `2.6·sin(2πt/3.8)+0.5·sin(2πt/1.9+1)` độ như renderer Vọng Nguyệt, cả chuông+dây+tua rua cùng quay, nền sau chuông là clean plate trời/mây không bóng ma/vệt, chuông nét đúng tỉ lệ. QA crop chuông ở hai cực đung đưa trên file cuối.

## Bài học 28/12 tối (role model + sample + bìa)
- **Vọng Nguyệt Tam Sinh là role model hình ảnh, lá, chuyển động chuông và hiệu ứng mưa** (Linh chốt 28/12 tối, supersede Lệ Hoa làm role model hình ảnh; giữ bài học nét rõ/không phủ mờ của Lệ Hoa). Mưa như Vọng Nguyệt: thưa, chỉ ngoài trời, không trong nhà/dưới hiên/trên áo cô gái; **gợn nước chỉ trên mặt nước** tại điểm mưa rơi, không gợn trên bờ/áo/cầu.
- **Bộ sample mẫu người và cảnh đã duyệt** (Linh: “Đây là bộ mẫu sample”, 28/12 tối): `~/workspace/your_files/huyen-su-theme/sample-mau-nguoi-canh/sample-{1,2,3,4,5,6}.jpg` + `sample-tong-hop.jpg` (1 đứng, 2 ngồi/quỳ bờ sông phản chiếu đúng, 3 khung cửa chuông trăng đào, 4 trăng hoa mặt nước, 5 cầu mưa, 6 bình minh biển mây chuông). Vẽ cảnh mới dùng bộ sample + Vọng Nguyệt làm reference, người nhỏ trong khung như sample, không vẽ cô gái khác dáng/tóc/váy.
- **Bìa mỗi bài cảnh riêng để phân biệt, giữ nguyên font thư pháp vàng cũ** (Linh 28/12 tối): reel v2 `bia-moi-mockup-v2-2026-12-28/`, ngang v3 native 16:9 `bia-ngang-v3-2026-12-28/`. Cấm kéo dãn bìa dọc thành ngang; bìa ngang vẽ native 1920×1080, kiểm tỉ lệ người/cảnh + dấu tên bài + đọc rõ thumbnail nhỏ. Facebook bìa đã đăng không đổi tại chỗ được; YouTube thay thumbnail được.
- Mockup cảnh mới **không lặp bố cục bài trước** (Linh bắt lặp khung cửa/biển mây ở Một Kiếp); đồ vật trong cảnh gọn gàng sạch sẽ (bàn trà một ấm hai chén trên khay), trăng tròn không méo.
- Sương khói lãng đãng bay sát mặt nước ở cảnh nước (Linh 28/12); subtitle không che người — cô gái thấp thì dời hộp chữ lên vùng nước trống phía trên, vẫn trong vùng an toàn Shorts.
- **Mưa như Vọng Nguyệt role model (Linh 28/12 tối: "sao lại mưa trong nhà, mưa thưa hơn", "gợn chỉ mặt nước"):** mưa thưa như renderer Vọng Nguyệt (110 hạt toàn khung, dài 22–40px, alpha ~110, một nét width 2 — cảnh có hiên/mái thì giảm tỉ lệ theo vùng ngoài trời, vd Một Kiếp cảnh hồ 52 hạt), mask cứng chỉ ngoài hiên: dưới mép mái, ngoài cột/tán cây, trên sàn/bàn/cô gái; cả hai đầu hạt mưa phải trong vùng ngoài trời. Gợn vòng chỉ trên mặt nước thật (dưới bờ xa/sương, trên sàn/cô gái), thưa. QA khung cảnh mưa trên file cuối.
- **Subtitle luôn ở vùng an toàn phía dưới, cấm để giữa video (Linh 28/12 22:05: “Text phải để ở vùng an toàn ở dưới chứ sao lại để giữa video?”)** — supersede quy tắc “cảnh cô gái thấp dời hộp chữ lên mặt nước phía trên đầu” ở trên: mọi cảnh hộp subtitle cố định dải tiền cảnh dưới 76–81% chiều cao, mép phải ≤880, trên tên kênh/tiêu đề Shorts; chạm gấu váy/mặt đất thì chấp nhận, không tự dời lên giữa khung. Bố cục cảnh vẽ cô gái phía trên để tránh che thân ngay từ mockup.
- **Lên lịch như bên Sciencepedia (Linh 28/12 22:35):** video Nguyệt Hồng Trần hẹn giờ thật trước trên cả Facebook Page và YouTube Studio (scheduled, cùng giờ hai kênh, bìa/mô tả/giới thiệu gắn sẵn), kiểm chứng trạng thái Scheduled đúng giờ/đúng kênh; cron tới giờ mới đăng chỉ là phương án dự phòng khi hẹn thật bị chặn, hẹn thật thành công thì hủy cron tương ứng để tránh đăng trùng. Related reel->ngang gắn khi platform cho phép, chưa gắn được lúc hẹn thì gắn ngay sau khi public và kiểm chứng.
- **Bìa ngang v4 chống kéo dãn (Linh 28/12 22:53 “Ảnh bìa vẫn bị kéo dãn” với v3):** bộ v4 `bia-ngang-v4-2026-12-28/bia-ngang-*-v4.jpg` 1920×1080 thay v3. Bài học đo được: vẽ thẳng 16:9 bằng model ảnh có thể bị kéo ngang hệ thống (~1,33×, trăng đo 295×223) — cách chắc: vẽ 4:3 (1920×1440) bố cục an toàn dải giữa rồi crop thẳng dải 1920×1080 không resize/stretch, hoặc vẽ 16:9 rồi đo trăng (ngang≈dọc) + tỉ lệ người/chữ trước khi giao; fail thì vẽ lại theo cách crop. QA bìa ngang ở thumbnail điện thoại 360–480px + crop chữ kiểm dấu.
- Cảnh hồ sen: thêm hiệu ứng cành hoa sen đung đưa nhẹ trong gió (Linh 28/12 23:16), biên độ nhỏ đúng vật lý, nền/mặt nước sau sen không méo/vệt, QA crop hai cực đung đưa.
- **Cành hoa sen đung đưa trong gió (Linh 28/12 23:16, cảnh hồ sen Nương Nhờ Cửa Phật):** cảnh có sen thì thêm hiệu ứng cành/hoa sen đung đưa nhẹ đúng vật lý, biên độ nhỏ quanh gốc cành, nền/mặt nước sau sen không méo/vệt, không kéo dãn hoa/lá sen; sen trong tranh ở xa/không tách sạch được thì thêm cành sen tiền cảnh vẽ khớp tông tranh ở mép khung. QA crop hai cực đung đưa trên file cuối.
- **Gói hiệu ứng cảnh chùa/hồ sen (Linh duyệt 28/12 23:17, Nương Nhờ Cửa Phật):** đường núi sương trôi sườn núi + lá nhỏ thưa + mây qua trăng; hiên chùa khói hương cuộn nhẹ + chuông đung đưa + nến lung linh rất nhẹ; quỳ Phật khói hương hai bên trôi chậm + nến phản chiếu sàn đá + chuông nhẹ trang nghiêm; hồ sen cành sen đung đưa + cánh sen nhỏ chạm nước + sương sát mặt nước + gợn chỉ mặt nước; sân chùa mây qua trăng + một nhành hoa rụng chậm đoạn Bridge + chuông + sương sân. Gió tà áo/bím chỉ khi sạch không méo. Hiệu ứng không sạch thì bỏ và báo rõ.
- **Hiệu ứng lá rơi trong Vọng Nguyệt Tam Sinh là role model của lá rơi** (Linh chốt lại 28/12 23:22): mọi cảnh lá rơi sau làm đúng cỡ/dáng/mật độ/tốc độ lá Vọng Nguyệt (dài ~10–24px khổ dọc, lá nhọn rõ gân, thưa, rơi trên xuống đung đưa/xoay nhẹ), không tự đổi kiểu lá.
- **Lá rơi Vọng Nguyệt là role model lá rơi (Linh chốt lại 28/12 23:22):** mọi cảnh lá rơi dùng đúng hiệu ứng lá Vọng Nguyệt Tam Sinh — 10–24px khổ dọc, dáng lá nhọn rõ gân, thưa, rơi trên xuống đung đưa/xoay nhẹ như `render_tam_sinh_video_v5.make_petals`, QA crop so khung Vọng Nguyệt.
- Bài học 28/12 đêm: lịch đăng video không chạy tay (manual run) trước giờ hẹn — tiến trình song song đã đăng sớm Một Kiếp Nhân Sinh ngang 23:11 thay vì hẹn, bìa cũ. Hẹn thật native trong Studio/Business Suite rồi cron chỉ kiểm chứng; kiểm tra draft/schedule trùng trước mọi upload; đăng sớm thì đưa YouTube Public -> Scheduled lại được, Facebook xóa bài sớm (Linh duyệt) giữ bài hẹn và reschedule.

## Bài học 28/12 đêm — Nương Nhờ Cửa Phật reel
- **Cành hoa sen đung đưa trong gió (Linh 28/12 23:16):** cảnh hồ sen thêm cành/hoa sen đung đưa nhẹ đúng vật lý — tách sprite hoa tiền cảnh + nụ sen từ tranh gốc (mask hồng + ellipse đầu hoa, stem mảnh), quay quanh gốc cành biên độ nhỏ ~±1,4° chu kỳ ~4,6s, nền nước sau sen clean plate diffusion mask hẹp, không kéo dãn hoa/lá, QA crop hai cực đung đưa trên file cuối. Sen xa/không tách sạch thì thêm cành tiền cảnh khớp tông ở mép khung và báo rõ.
- **Lá rơi Vọng Nguyệt là role model lá rơi (Linh chốt lại 28/12 23:22):** dùng đúng `leaf_sprite`/`make_petals` của `render_tam_sinh_video_v5` — 3 lớp sâu, lá 10–24px khổ dọc, dáng nhọn rõ gân/cuống, tint úa, rơi trên xuống đung đưa/xoay/lật, thưa; QA crop so khung Vọng Nguyệt trên file cuối.
- **Clean plate chuông:** mask plate phải **rộng hơn alpha sprite** (không thì mép chuông gốc lộ thành bóng đôi ở cực đung đưa); plate chuông clone texture nền lệch trái (gỗ/xà) + feather — diffusion/interpolation để vệt đen phẳng dưới chuông. Alpha tua rua đo thật ~8px, geom rộng hơn là vệt đen xoay theo sprite. QA crop chuông hai cực phóng to trên file cuối, không chỉ khung test.
- Gói hiệu ứng cảnh chùa (Linh duyệt 28/12 23:17): sương sườn núi/mặt nước/sân trôi cục bộ blur, khói hương cuộn bay lên, nến Phật đài lung linh rất nhẹ + phản chiếu sàn, mây qua trăng, cánh sen/hoa nhỏ rơi đúng cảnh, gợn chỉ mặt nước; gió tà áo/bím không tách sạch thì bỏ và báo rõ. Renderer mẫu: `~/workspace/huyen-su-theme/render_nuong_nho_v1.py`.
- Bài chùa sen đổi tên 29/12: “Nương Nhờ Cửa Phật” -> **“Nương Bóng Từ Bi”** (Linh 07:49); tiêu đề/mô tả/hashtag #NuongBongTuBi/bìa dùng tên mới, lyric giữ nguyên.
- Bài học 29/12: cành sen đung đưa KHÔNG tách sprite hoa/thân từ tranh (mask thân mảnh lệch cột pivot làm thân bị cắt, hoa lơ lửng mép khung — Linh bắt ở bản ngang Nương Nhờ Cửa Phật 2:30). Cách đúng: warp cục bộ tranh nguyên vẹn, độ lệch tăng dần từ gốc cành chìm nước tới đầu hoa, gaussian quanh thân sen, biên độ ~3-4px; QA chuỗi khung 0,5s quanh hai cực trên file cuối cả reel + ngang.
- Đổi tên bài 29/12: “Nương Nhờ Cửa Phật” -> “Nương Bóng Từ Bi” (bìa reel/ngang vẽ lại chữ đúng dấu, lyric/subtitle giữ nguyên).
- Upload Facebook/YouTube giữ bitrate cao: bản nén ~1,5 Mbps lên Facebook bị mờ rõ cảnh tối (Linh 29/12 09:39). Facebook đăng bản gốc/bitrate video ≥5 Mbps (reel 1080×1920, ngang 1920×1080), không dùng bản nén nhẹ cho Facebook; bản nén <75MB chỉ khi YouTube grant giới hạn, ưu tiên ~4-6 Mbps trong giới hạn.
- Bài học 29/12: (1) Hiệu ứng tách sprite từ tranh (sen/chuông) dễ cắt thân/lơ lửng — ưu tiên warp cục bộ tranh nguyên vẹn quanh gốc, QA chuỗi khung hai cực; sprite chỉ khi mask liền thân + clean plate sạch. (2) Đổi tên bài phải đổi mọi bề mặt: tiêu đề/mô tả/hashtag/caption/bìa/file, kiểm chứng từng nơi. (3) Bitrate upload quyết định độ nét sau nén nền tảng: Facebook bản gốc ≥5Mbps, YouTube nén sát giới hạn ~70-72MB; rà bitrate cả bài đã hẹn trước giờ lên sóng. (4) Facebook có giới hạn đăng/ngày — gom việc đăng/thay trong ngày, ưu tiên bài hẹn sắp lên sóng trước bài thay thế. (5) Rà định kỳ toàn kênh: caption tên cũ, mô tả sai ngôn ngữ, bìa không đầy khung/vệt đen, Related, bìa sai dấu, chuông chuẩn cũ, view bất thường; sửa tại chỗ trước, thay bản khi view thấp. (6) Studio nhiều tài khoản: xác minh channel ID + đúng tài khoản chủ kênh trước khi sửa, không đăng nhập nhầm tài khoản kênh khác. (7) Thay bản: đăng mới public + kiểm chứng + Related rồi mới xóa cũ.
- Mockup QA độ thẳng: sân/mặt đất bằng phẳng, chân trời thẳng, cột/mái thẳng đứng, nàng đứng thẳng — ảnh dốc chéo là lỗi (Linh 29/12 cảnh 2 Ba Sinh).
- Chuông: chuông nhỏ mới đung đưa; chuông lớn để tĩnh, không hiệu ứng đung đưa (Linh 29/12 cảnh cổng Ba Sinh).
- Bài học 29/12: (1) bìa reel Sciencepedia role model Ung thư bắt đầu từ đâu, bìa khung video chữ nhỏ là lỗi, sửa toàn set 13 bài; (2) bitrate đăng: FB gốc ≥5Mbps, YT ~70MB, audit trước giờ lên sóng; (3) chuông nhỏ đung đưa, chuông to tĩnh; (4) cánh hoa rõ hình rơi từ cây hoa, chấm trắng trên nước là lỗi; (5) subtitle đo tâm hộp x540±5 từng dòng, báo gate kèm số đo; (6) mockup sân/chân trời thẳng; (7) sen warp cục bộ không sprite; (8) một lỗi rà toàn bộ set cùng loại.
- Chuông to tĩnh hoàn toàn, chỉ chuông nhỏ mới đung đưa (Linh 29/12 Ba Sinh cảnh 4). Subtitle hộp căn giữa tâm khung 540±5px mọi dòng, mép phải ≤880: dòng dài xuống 2 dòng/cỡ nhỏ hơn, cấm dời hộp lệch trái; QA bảng đo tâm từng dòng (Linh 29/12 cảnh 5 Ba Sinh lệch trái).
- Hoa rơi theo số đo role model Vọng Nguyệt (Linh 29/12 Ba Sinh v2 "không làm theo role model hoa rơi à"): cánh dài 10-19px khổ dọc (lớp giữa 10-18), alpha 158-222, palette nhạt khử bão hòa ~55% về xám + tint trầm, blur 0.25-0.6, flip 0.45+0.55|cos|, xoay nhẹ. Cấm cánh 31-37px hồng đậm alpha ~230 (đốm kẹo nổi trên tranh tối). QA crop so cạnh khung role model trước giao.
- Kiểm tra chính tả mọi text trước giao/đăng: bìa, subtitle, caption, tiêu đề, mô tả — OCR + xem crop chữ, đối chiếu tên bài/lyric từng dấu (vd Bóng không phải Bớng, Vong không phải Vông). Sai một dấu là fail QA (Linh 29/12).
- Khung cảnh quanh mộ đồng nhất mọi cảnh (Linh 29/12 Mộng Tàn Bên Mộ Cố Nhân): cùng nấm mồ/bia đá/cây hoa cạnh mộ/đồi cỏ/đường, chỉ đổi góc máy/thời điểm sáng; hoa rơi phải có cây hoa rõ ràng cạnh mộ làm nguồn cánh rơi khớp màu.
- Hoa rơi phân bố khắp chiều ngang khung hình, thưa rõ hình cỡ role model, gió đưa ngang, nguồn cây hoa vẫn có trong cảnh; cảnh hoa bay ngang giữ nguyên kiểu bay ngang (Linh 29/12 Mộng Tàn Bên Mộ Cố Nhân cầu đá). QA đếm cánh trái/giữa/phải trên khung cuối.

## Gate HD bắt buộc trước đăng (Linh, 2026-12-30: “thêm vào”)

Áp cùng chuẩn HD Sciencepedia cho Nguyệt Hồng Trần và Tuệ Pháp; thiếu một mục là **fail, chặn đăng/hẹn**, sửa/encode lại rồi QA lại trên đúng file sẽ tải lên:

1. **Tải lên HD trên Facebook:** kiểm chứng trực tiếp công tắc **Tải lên HD** trong cài đặt Facebook/Meta Business Suite của đúng Page trước khi đăng; chưa nhìn thấy trạng thái bật trên Page thật thì không báo “đã bật”, không coi là qua gate.
2. **Độ phân giải native 1080p, không upscale giả:** reel/Shorts dọc 9:16 **1080×1920** full-bleed; video ngang 16:9 **1920×1080**. Cấm bản 720p, letterbox/dải mờ lấp, kéo dãn/crop-cover làm mất chi tiết.
3. **FPS rõ ràng:** **30 hoặc 60 fps**, mặc định 30, nhất quán toàn video; fps khác/lệch spec là fail.
4. **Encode một lần từ nguồn nét, bỏ trần nén:** cấm trần bitrate kiểu `maxrate 950k`, cấm file nén hai lần/`upload85`/`upload70`, cấm dùng preview nhẹ (<45MB để duyệt chat) làm file đăng. Mục tiêu bitrate video: ngang **6–8 Mbps**, reel **5–6 Mbps** (Facebook bản gốc **≥5 Mbps**; bản ~1,5 Mbps là fail). YouTube dùng cùng file gốc nét khi tải được; chỉ khi công cụ tải lên giới hạn dung lượng mới nén một lần sát giới hạn, vẫn phải đạt sàn bitrate của gate, không hạ xuống bản mờ.
5. **QA đếm số trên đúng file tải lên (không đo file preview/file khác):** ffprobe ghi rõ độ phân giải, fps, codec (H.264), bitrate video, thời lượng; kèm loudness/blackdetect và xem khung thật. Báo gate kèm số đo từng mục; sai spec/dưới sàn bitrate là fail chặn đăng, không đăng trước sửa sau.
6. **Rà bài đã hẹn trước giờ lên sóng:** mọi bài scheduled trên Facebook/YouTube phải qua gate HD trên file đã hẹn; file mờ/dưới sàn thì thay bản nét trước giờ phát, kiểm chứng không tạo trùng.
7. **Kiểm chứng HD thật sau đăng:** sau khi public/hẹn, mở bài thật trên Facebook và YouTube kiểm chất lượng phát HD, bìa, subtitle, Related/ghim; nền tảng chỉ phát SD/mờ rõ thì báo đúng trạng thái, xử lý lại, không báo “đã nét” chỉ dựa trên file nguồn.

- **Commit + push mọi thay đổi skill (Linh, 2026-12-29):** mọi sửa đổi skill music-video đều đồng bộ sang repo thuylinh25/nguyethongtran (skills/music-video/SKILL.md), commit và push ngay, kiểm chứng remote.
- **Bài học nào cũng tự động commit + push ngay, không chờ hỏi (Linh, 01/01/2027):** bất kỳ bài học nào rút ra trong lúc làm video (lỗi Linh bắt, QA fail, chuẩn mới) đều tự ghi vào skill này, đồng bộ repo thuylinh25/nguyethongtran, commit và push ngay trong cùng lượt làm việc, kiểm chứng hash trên remote rồi mới báo xong — không chờ Linh hỏi "push chưa", không để bài học chỉ nằm trong chat/memory.

## Bài học bổ sung 30/12/2026–01/01/2027 (rà soát + push 01/01/2027)
- **≥100 lượt xem giữ nguyên, không đăng lại/thay bản** (Linh chốt 26/12, áp lại 31/12): trước mọi xóa/thay bài đã public phải kiểm lượt xem live ngay lúc đó; bài ≥100 view chỉ sửa tại chỗ (caption/bìa YouTube/Related), thay bản cần lệnh riêng của Linh. Bài thay HQ/bìa sai dấu cũng không ngoại lệ.
- **Quota Facebook: suất hẹn mới ưu tiên trước bài thay** (Linh 31/12: “Giữ Đào Xưa 06:30, bài thay dời 02/01”): giới hạn đăng/ngày chạm trần nhiều ngày liên tiếp (29–31/12); lịch sáng hôm phát hẹn suất mới trước, bài thay lùi sáng hôm sau, không để bài thay ăn quota của bài mới. Kết quả đăng không chắc chắn thì kiểm Page trước, cấm tự đăng lại gây trùng.
- **Facebook bỏ qua bìa `attached_pic` trong file tải lên** (đợt thay HQ 30–31/12): thumbnail thành ô đen hoặc khung cảnh không chữ tiêu đề, gắn bìa thủ công qua trình duyệt cũng không giữ; bìa bài Facebook đã đăng không đổi tại chỗ được. Không báo “bìa Facebook đúng” khi chưa thấy trên Page/thiết bị thật; bìa chữ chỉ chắc chắn trên YouTube (thay thumbnail tại chỗ được).
- **Cảnh không cây: tuyết chấm trắng nhỏ mờ, không hoa rơi** (Linh 31/12 “các cảnh không có cây, có hoa thì đổi thành bông tuyết rơi”; 01/01 “thay bông tuyết bằng chấm trắng cho giống tuyết”): tuyết là chấm trắng nhỏ, thưa, mờ — không bông sáu cánh trang trí, không đốm hồng. Hoa rơi chỉ từ cây hoa có trong cảnh; hoa mặt đất không sinh cánh rơi; không trộn hoa + lá một cảnh. Chấm trắng này là tuyết, khác lỗi “chấm trắng trên nước” của cánh hoa.
- **Sao băng thưa chỉ trong cảnh trời sao thật** (Linh 31/12, supersede cấm sao băng toàn cục cho đúng loại cảnh đó): cảnh bầu trời sao/galaxy được sao băng thưa, mờ; cảnh khác không thêm sao nhấp nháy/sao băng, sao vẽ sẵn giữ tĩnh. Không đom đóm, không chim bay thêm.
- **Rà toàn bộ set khi Linh chỉ một lỗi** (01/01): Linh ra lệnh bỏ kiếm Nhất Niệm Thành Ma thì rà kiếm/vũ khí cả 8 cảnh + 2 bìa + cảnh bão trăng đỏ, không chỉ cảnh được chỉ; Linh chỉ “bỏ bóng mờ ở xa” cảnh 3 Tam Sinh Bất Phụ thì rà bóng người lạ cả 7 cảnh còn lại + 2 bìa. Một lỗi = audit cả set cùng loại trước khi giao lại. Nàng một mình, không nhân vật nam/bóng người xa.
- **Cấm warp váy/thân nàng** (Linh 31/12 “người đang bị đung đưa?”): warp váy ±2,6px làm nàng đung đưa thấy rõ; chuyển động camera là đủ, nàng giữ nguyên hình mọi khung. Gió tà áo chỉ khi tách sạch và không méo thân, QA chuỗi khung.
- **Đo tỉ lệ trăng W/H chống kéo dãn mọi cảnh + bìa** (Linh 31/12 cảnh cầu Mộng Tàn Bên Mộ Cố Nhân dãn ~14–15%, trăng 1,14–1,16 so gốc 0,99): đo trăng ngang/dọc từng cảnh ngang và bìa, lệch >~5% là fail; vẽ 4:3 bố cục dải giữa rồi crop thẳng 1920×1080 không resize, hoặc sửa dãn dọc rồi crop thẳng. Không crop/stretch cảnh dọc thành ngang hay ngược lại.
- **Cân tông/loudness từng đoạn trước khi nối reel** (Đào Xưa Đợi Người 30/12): đoạn cắt Chorus/Final nhảy 4,7 LU và sáng tiếng hơn hẳn Verse; đo loudness + tông từng đoạn, cân gain/EQ trước crossfade, chênh lệch đoạn còn ~0,7 LU. Áp cả bản ngang khi automation theo đoạn.
- **Trần tải YouTube <65MB, Facebook ≥5Mbps** (29–31/12): file ngang 72,4MB rớt grant tải lên nhiều lần; bản YouTube nén một lần dưới 65MB (reel ~2,4–4,3 Mbps, ngang dài có thể ~1,0–1,5 Mbps — báo rõ đánh đổi mềm hơn), Facebook giữ bản ≥5 Mbps. Preview duyệt chat <45MB nhưng phải nét 1080p đủ phán đoán, preview mờ gây báo lỗi giả; preview không bao giờ là file đăng.
- **Mockup không lặp bố cục bài trước, gửi từng ảnh riêng** (Linh 31/12 Hồng Y Vấn Thiên “đang bị lặp nhiều, toàn cảnh nhìn trăng”): 8 cảnh bố cục khác nhau khớp lyric, không toàn cảnh ngắm trăng; tay chắp trước ngực khuất sau lưng, cấm chắp sau lưng trên bím tóc/lộ khuỷu tay; sân/chân trời thẳng, nàng đứng thẳng.
