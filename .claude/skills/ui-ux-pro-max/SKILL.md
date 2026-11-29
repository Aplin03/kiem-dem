---
name: ui-ux-pro-max
description: Thiết kế lại UI/UX cho app field-ops chạy offline trên điện thoại (một tay, ngoài nắng, găng tay). Dùng khi cần thêm thao tác mới vào màn hình chật, thu gọn nhóm nút trùng vai trò, hoặc rà soát a11y/tap-target/tương phản trước khi code. Trigger: "thiết kế lại UI", "thu gọn", "tối ưu UX", "thêm nút X vào sheet", hoặc gõ /ui-ux-pro-max.
argument-hint: "<màn hình | thành phần cần sửa>"
---

# /ui-ux-pro-max — UX field-ops: một tay, ngoài nắng, offline

Luật bất biến (áp cho mọi đề xuất UI của app này):

- **UX-FIELD-001 Một tay.** Thao tác chính nằm trong vùng ngón cái (nửa dưới màn hình 5–6.7"). Nút chính tay phải, nút phụ tay trái.
- **UX-FIELD-002 Tap-target ≥ 44×44px** (`min-height:44px` đã có mặc định); icon-only nút phải có `aria-label`.
- **UX-FIELD-003 Ngoài nắng.** Tương phản ≥ 4.5:1 cho text, ≥ 3:1 cho stroke nút; không dùng xám nhạt trên trắng cho thông tin quan trọng.
- **UX-FIELD-004 Không `alert/confirm/prompt`.** Dùng `toast()` + sheet. Xoá/nguy hiểm: bấm 2 lần xác nhận (pattern có sẵn ở nút `#wipe`).
- **UX-FIELD-005 Chật thì thu gọn, không bỏ.** Nhóm > 2 nút cùng vai trò và không bấm thường xuyên → gộp vào 1 chip hiển thị trạng thái hiện tại + popover/sheet chọn lại; giữ nguyên role group + aria-label.
- **UX-FIELD-006 Offline-first.** Không tải CDN/font/icon online lúc runtime (§CLAUDE.md #7). Dùng emoji/SVG inline.
- **UX-FIELD-007 Giữ convention đã dùng.** Màu brand `#0b6a3b`, bảng trạng thái `ST`, class `.ghost`, `.row2`, `.dlg*`. Không đổi tên id/class đã có mà không migrate.
- **UX-FIELD-008 Thao tác không chắc chắn phải huỷ được.** Camera/dời vị trí/xoá → luôn có đường lùi hiển thị ngay (nút huỷ, hoặc modeBar đã có sẵn).
- **UX-FIELD-009 Tuỳ chọn ≠ bắt buộc.** Field optional không được chiếm vertical space của happy path. Dùng nút phụ (ghost, icon nhỏ) để mở panel chi tiết.
- **UX-FIELD-010 Dữ liệu người dùng là thiêng.** Thêm object store/version IndexedDB phải có migration (`onupgradeneeded` theo nhánh `oldVersion`), không wipe dữ liệu cũ.

## Quy trình (đọc trước khi sửa UI)

1. **Đọc hiện trạng.** Mở `index.html`, xác định component bị đụng (id/class), ghi ra: *vai trò · tần suất bấm · vị trí trong flow*.
2. **Đề xuất ≥ 2 phương án**, nêu đánh đổi (diện tích, số thao tác, rủi ro nhầm). Chọn theo P2 §AGENTS.md: đúng-an toàn > đường lùi > bền-đơn giản > UX > tốc độ.
3. **Demo HTML tĩnh** (CLAUDE.md §4): 1 file snippet copy-paste chạy được, dữ liệu giả, thao tác bấm thử — chưa đụng `index.html` thật.
4. **Checklist duyệt cho user:**
   - [ ] Layout OK ở 360×640 (điện thoại nhỏ nhất thực tế)?
   - [ ] Tap-target đủ cho ngón cái đeo găng?
   - [ ] Hiểu được khi chưa đọc hướng dẫn?
   - [ ] Không che mất bản đồ / cây đang chọn?
5. **Áp vào `index.html`** chỉ sau khi user OK demo. Mỗi GĐ một thay đổi.
6. **Cách test cuối mỗi GĐ:** 3–5 bước tay trên điện thoại/emulator; nêu rõ regression cần kiểm (`#shNext`, `#autoNext`, migration IndexedDB).

## Pattern gợi ý cho app này

- **Thu gọn nhóm nút.** Thay 4 nút vuông bằng 1 chip "Hướng: → Trái→Phải [Đổi]"; chạm Đổi → popover 2×2 hiện tại, đóng khi chọn xong.
- **Tuỳ chọn ngầm.** Nút ảnh/ghi âm/đo đạc → icon nhỏ cùng hàng với nút `✥ Dời vị trí`, mặc định ẩn panel preview, có badge số lượng.
- **Camera trên mobile web offline.** `<input type="file" accept="image/*" capture="environment">` mở app camera hệ thống; file nhận về resize bằng `<canvas>` (max 1280px cạnh dài, JPEG 0.82 ~150–300KB), lưu Blob vào IndexedDB store `photos` (key `<ma_cay>__<ISO+07>`).
- **Preview.** Thumbnail 72px hàng ngang trong sheet, chạm để xem to trong dialog, có nút 🗑 xoá.
- **Export.** CSV cây giữ nguyên format (không nhúng ảnh), thêm cột `so_anh`; ảnh xuất riêng bằng nút "📦 Xuất ảnh (ZIP)" ở Menu (dùng JSZip local — hoặc tạm thời chia sẻ từng ảnh qua Web Share API).

## Báo cáo khi xong

Màn hình đã sửa · trước/sau (ảnh hoặc mô tả) · tap-target đo được · tương phản · regression đã test · file JSON/IndexedDB version đã migrate · còn treo.
