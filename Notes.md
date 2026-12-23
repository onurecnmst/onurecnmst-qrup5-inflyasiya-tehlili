# Layihə Qeydləri (Qrup 5 — Qiymət Dəyişməsi / İnflyasiya Təhlili)

## 1. Məlumatların təmizlənməsi üzrə qərarlar
- İlkin `qrup5_qiymetler.csv` faylında **181 sətir** var idi (5 məhsul × 36 ay = 180 olmalıdır). `drop_duplicates()` ilə **1 dublikat sətir** silindi.
- Məhsul adları `.str.strip().str.title()` ilə standartlaşdırıldı (`'Süd (1 L) '` və `'düyü (1 kq)'` daxil olmaqla **7 variant → 5 məhsul**).
- Qeyri-real qiymətlər (`<= 0` və `> 10 AZN`, yəni `0.00` və `25.60 AZN`) əvvəlcə `NaN` edildi.
- Boş xanalar **ədədi orta əvəzinə median** ilə dolduruldu (hər məhsulun öz medianı ilə). Səbəb: `25.60 AZN` kimi kənar dəyər ortanı (`2.06 AZN`) mediandan (`1.46 AZN`) xeyli yuxarı çəkirdi; median isə kənar dəyərlərə dayanıqlıdır.
- Nəticədə **`qrup5_temiz.csv`** bazası alındı (`180 sətir, 3 sütun, 0 boş xana`).

## 2. Təhlil və vizuallaşdırma qeydləri
- 36 ay ərzində heç bir məhsulda ucuzlama qeydə alınmayıb:
  - Düyü (1 Kq): `2.51 → 3.65 AZN` (**+45.42%**, Yüksək artım)
  - Tərəvəz Yağı (1 L): `2.99 → 4.17 AZN` (**+39.46%**, Yüksək artım)
  - Süd (1 L): `1.38 → 1.62 AZN` (**+17.39%**, Orta artım)
  - Çörək (Ədəd): `0.55 → 0.64 AZN` (**+16.36%**, Orta artım)
  - Benzin (1 L): `0.95 → 1.03 AZN` (**+8.42%**, Orta artım)
- Qrafiklər `matplotlib` ilə hazırlanıb və repo-ya əlavə edilib: `qrafik1_xetti.png` və `qrafik2_sutunlu.png`.

## 3. Modelin və təhlilin məhdudiyyətləri
- Xətti qrafikdə **2024-cü ilin əvvəlində Düyü** qiymətində qısamüddətli sıçrayış görünür; `10 AZN` həddindən aşağı olduğu üçün təmizləmədə silinməyib.
- **Benzin** dövlət tənzimləməsinə məruz qaldığı üçün qiymət xətti deyil, pilləli dəyişir; buna görə xətti reqressiya aşağı uyğunluq göstərib (**R² = 0.17**).
- **Süd** və **Benzin** üzrə 42-ci ay proqnozunun cari qiymətdən bir qədər aşağı olması trend xəttinin son müşahidədən aşağıda keçməsi ilə bağlıdır.
- **R²** yalnız keçmiş 36 aylıq məlumatlara uyğunluğu ölçür, gələcək proqnoza 100% zəmanət vermir; mövsümi təsirlər və makroiqtisadi şoklar nəzərə alınmayıb.

## 4. İş bölgüsü və GitHub strukturu
- Mərhələ 1 (İdxal və diaqnoz): Vasif Hüseynov — `vasif-merhele-1` (`vasif_merhele_1.ipynb`)
- Mərhələ 2 (Təmizləmə): Ənvər Tağıyev — `enver-merhele-2` (`enver_merhele_2.ipynb`)
- Mərhələ 3 (Qiymət dəyişməsi): Aysun İxtiyarova — `aysun-merhele-3` (`aysun_merhele_3.ipynb`) 
- Mərhələ 4 (Vizuallaşdırma): Duyğu Cəfərova — `duygu-merhele-4` (`duygu_merhele_4.ipynb`)
- Mərhələ 5 (Xətti reqressiya proqnozu): Onur İsmayılzadə — `main` (`qrup5_umumi.ipynb`)
- Ümumi statistika: **6 branch, 14 commit, 5 merged Pull Request**.

## 5. AI istifadə qeydi
Bu layihədə süni intellekt alətindən yalnız kodların strukturlaşdırılması, xətaların aradan qaldırılması və hesabat sənədinin tərtibatında köməkçi vasitə kimi istifadə olunmuşdur. Bütün hesablamalar, qrafiklər və GitHub əməliyyatları komanda üzvləri tərəfindən Google Colab mühitində icra edilərək yoxlanılmışdır.
