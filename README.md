# Flooring Expansion Gap & Waste Calculator

Tiện ích JavaScript hỗ trợ ước tính **khe hở giãn nở chu vi (perimeter expansion gap)** và **tỷ lệ hao hụt cắt ván** khi thi công sàn gỗ công nghiệp HDF (`8–12 mm`) hoặc sàn nhựa hèm khóa SPC (`5–8 mm`) tại căn hộ chung cư TP.HCM.

## Vì sao cần chừa khe hở giãn nở?

Trong điều kiện khí hậu nhiệt đới ẩm tại TP.HCM, độ ẩm không khí thay đổi mạnh giữa mùa khô và mùa mưa, đồng thời các căn hộ hướng Tây thường có biên độ nhiệt cao ở khu vực gần ban công, cửa kính. Nếu lắp ván sát chân tường hoặc đóng nẹp quá khít, mặt sàn không có không gian co giãn sẽ dễ bị đội hèm, phồng rộp hoặc phát tiếng kêu cót két.

## Hàm tính toán nhanh (`calcExpansionGapMm`)

```javascript
/**
 * Ước tính khe hở giãn nở chu vi tối thiểu (mm) theo chiều dài phòng và loại vật liệu.
 * @param {number} roomLengthM - Chiều dài lớn nhất của mặt sàn liên thông (mét)
 * @param {'hdf-8mm'|'hdf-12mm'|'spc-5mm'|'spc-8mm'} materialType - Loại ván sàn
 * @returns {{ minGapMm: number, recommendedGapMm: number, needsTransitionProfile: boolean, wasteRatePercent: number }}
 */
export function calcExpansionGapMm(roomLengthM, materialType = 'hdf-12mm') {
  const length = Math.max(1, Number(roomLengthM) || 0);
  const isSpc = materialType.startsWith('spc');

  // Sàn gỗ HDF giãn nở ẩm nhiều hơn lõi đá SPC
  const baseGap = isSpc ? 6 : 10;
  const extraGap = length > 6 ? Math.ceil((length - 6) * (isSpc ? 0.5 : 1)) : 0;
  const minGapMm = Math.min(isSpc ? 10 : 15, baseGap + extraGap);

  return {
    minGapMm,
    recommendedGapMm: minGapMm + 2,
    needsTransitionProfile: length > (isSpc ? 12 : 10),
    wasteRatePercent: isSpc ? 5 : 7, // Hao hụt lắp thẳng tham khảo
  };
}
```

## Bảng thông số khe hở chu vi tham khảo

| Loại vật liệu | Độ dày phổ biến | Khe hở tối thiểu | Khe hở khuyến nghị | Chiều dài liên thông tối đa không cần nẹp T |
|---|---|---|---|---|
| Sàn gỗ công nghiệp HDF | 8 mm – 12 mm | 10 mm | 12 mm – 15 mm | ~8 – 10 m |
| Sàn nhựa hèm khóa SPC | 5 mm – 8 mm | 6 mm | 8 mm – 10 mm | ~10 – 12 m |

## Tài liệu tham khảo vật liệu

Xem thông số kỹ thuật các dòng ván công nghiệp cốt thường và cốt xanh chống ẩm (AC4/AC5, 8 mm – 12 mm) tại: [Sàn gỗ công nghiệp Vua Gỗ](https://vuago.vn/san-go-cong-nghiep/).

---

**Đơn vị chia sẻ:** Vua Gỗ (`CÔNG TY TNHH M.K FULLHOUSE`) · Số 484 Nguyễn Văn Quá, Phường Đông Hưng Thuận, TP. Hồ Chí Minh · Hotline `0839 888 820`.
