# Git Stash ve Geri Alma Komutları

## Nerede karşılaştım?
BTK Akademi'deki "Versiyon Kontrolleri: Git ve GitHub" kursunda karşılaştım.

## Ne öğrendim?
Commit etmeye henüz hazır olmayan değişiklikleri kaybetmeden başka bir dala geçmek için `git stash` ile geçici olarak rafa kaldırabileceğimi öğrendim. Rafa kaldırılan değişiklikleri `git stash pop` ile geri alıp listeden silebilir ya da `git stash apply` ile listeden silmeden uygulayabilirim.

Geri alma işlemlerinde ise duruma göre farklı komutlar kullanılıyor:
- `git restore [dosya]`: Henüz commit edilmemiş değişiklikleri geri alır.
- `git reset [commit_id]`: Belirtilen commit'e döner, aradaki commit'leri siler ama dosyalardaki değişiklikleri korur (`--hard` eklenirse dosyalar da kalıcı silinir).
- `git revert [commit_id]`: Geçmişi silmeden, hatalı commit'in değişikliklerini tersine çeviren yeni ve güvenli bir commit oluşturur.

## Örnek
Bir dalda çalışırken yarım kalan değişikliği rafa kaldırıp sonra geri çağırma ve güvenli geri alma örneği:

```bash
# Yarım kalan değişiklikleri geçici olarak rafa kaldır
git stash

# Başka bir dala geçip işini hallet, sonra geri dön
git switch main
git switch ozellik-dali

# Raftaki son değişikliği geri getir ve listeden sil
git stash pop

# Geçmişteki bir commit'i (örneğin a1b2c3d) geçmişi bozmadan güvenli şekilde geri al
git revert a1b2c3d
```
## Kaynak
[BTK Akademi - Versiyon Kontrolleri: Git ve GitHub](https://www.btkakademi.gov.tr/portal/course/versiyon-kontrolleri-git-ve-github-19439)
