from neo4j import GraphDatabase
import json
import os


# Proje 3: MovieGraphPy - Neo4j Python Uygulaması

class MovieGraphApp:
    def __init__(self, uri, user, password):
        try:
            self.driver = GraphDatabase.driver(uri, auth=(user, password))
            # Bağlantıyı test et
            with self.driver.session() as session:
                session.run("RETURN 1")
            print(">> Neo4j Bağlantısı Başarılı.")
        except Exception as e:
            print(f"!! HATA: Neo4j'e bağlanılamadı. Lütfen sunucunun açık olduğundan emin olun.\nHata Detayı: {e}")
            self.driver = None

    def close(self):
        if self.driver:
            self.driver.close()

    def film_ara(self):
        if not self.driver:
            print("!! Bağlantı yok.")
            return None

        keyword = input("Aranacak film adı (Kısmi arama): ").strip()
        if not keyword:
            print("!! Uyarı: Boş arama yapamazsınız.")
            return None

        query = """
        MATCH (m:Movie)
        WHERE toLower(m.title) CONTAINS toLower($keyword)
        RETURN m.title AS title, m.released AS released
        ORDER BY m.released DESC
        """

        try:
            with self.driver.session() as session:
                result = session.run(query, keyword=keyword)
                movies = list(result)

                if not movies:
                    print(">> Sonuç yok. Başka bir kelime deneyin.")
                    return None

                print(f"\n--- '{keyword}' İçin Arama Sonuçları ---")
                for i, record in enumerate(movies, 1):
                    print(f"{i}) {record['title']} ({record['released']})")

                return movies  # Seçim için listeyi döndür
        except Exception as e:
            print(f"!! Sorgu hatası: {e}")
            return None

    def film_detay_ve_json(self, secilen_film_title):
        # 1. Detayları Getir (Yönetmen ve Oyuncular)
        query_details = """
        MATCH (m:Movie {title: $title})
        OPTIONAL MATCH (p:Person)-[:DIRECTED]->(m)
        OPTIONAL MATCH (a:Person)-[:ACTED_IN]->(m)
        RETURN m.title as title, m.released as released, m.tagline as tagline,
               collect(DISTINCT p.name) as directors,
               collect(DISTINCT a.name) as actors
        """

        try:
            with self.driver.session() as session:
                result = session.run(query_details, title=secilen_film_title)
                record = result.single()

                if record:
                    print("\n" + "=" * 30)
                    print(f"FİLM: {record['title']} ({record['released']})")
                    print(f"Tagline: {record['tagline'] if record['tagline'] else 'Yok'}")

                    print("\n--- Yönetmen(ler) ---")
                    if record['directors']:
                        for d in record['directors']: print(f"- {d}")
                    else:
                        print("Bilgi yok.")

                    print("\n--- Oyuncular (İlk 5+) ---")
                    actors = record['actors']
                    if actors:
                        for a in actors[:10]:
                            print(f"- {a}")
                        if len(actors) > 10: print("...")
                    else:
                        print("Bilgi yok.")
                    print("=" * 30)

                    return record['title']
                else:
                    print("!! Film detayına ulaşılamadı.")
                    return None
        except Exception as e:
            print(f"!! Detay getirme hatası: {e}")
            return None

    def graph_json_olustur(self, film_title):
        if not film_title:
            print("!! Önce bir film arayıp seçmelisiniz.")
            return

        # Düğüm ve İlişkileri Çeken Sorgu
        query_graph = """
        MATCH (m:Movie {title: $title})
        OPTIONAL MATCH (p:Person)-[r:ACTED_IN|DIRECTED]->(m)
        RETURN m, p, type(r) as rel_type
        """

        try:
            with self.driver.session() as session:
                result = session.run(query_graph, title=film_title)

                nodes = []
                links = []
                added_node_ids = set()

                # Veriyi işle
                records = list(result)
                if not records:
                    print("Graf verisi bulunamadı.")
                    return

                # İlk kayıttan film bilgisini alıp node olarak ekleyelim
                movie_node = records[0]['m']

                # GÜNCELLEME: .id yerine .element_id kullanıldı (Hata mesajını önlemek için)
                movie_id = f"m_{movie_node.element_id}"

                if movie_id not in added_node_ids:
                    nodes.append({
                        "id": movie_id,
                        "label": "Movie",
                        "title": movie_node.get('title'),
                        "released": movie_node.get('released')
                    })
                    added_node_ids.add(movie_id)

                for rec in records:
                    person = rec['p']
                    rel_type = rec['rel_type']

                    if person:
                        # GÜNCELLEME: .id yerine .element_id kullanıldı
                        person_id = f"p_{person.element_id}"

                        if person_id not in added_node_ids:
                            nodes.append({
                                "id": person_id,
                                "label": "Person",
                                "name": person.get('name'),
                                "born": person.get('born')
                            })
                            added_node_ids.add(person_id)

                        # İlişki (Link)
                        links.append({
                            "source": person_id,
                            "target": movie_id,
                            "type": rel_type
                        })

                output_data = {"nodes": nodes, "links": links}

                # Klasör kontrolü
                if not os.path.exists('exports'):
                    os.makedirs('exports')

                with open('exports/graph.json', 'w', encoding='utf-8') as f:
                    json.dump(output_data, f, indent=4, ensure_ascii=False)

                print(f"\n>> BAŞARILI: '{film_title}' için ağ verisi 'exports/graph.json' dosyasına yazıldı.")

        except Exception as e:
            print(f"!! JSON oluşturma hatası: {e}")


def main():
    uri = "bolt://localhost:7687"
    user = "neo4j"

    password = "12345678"

    app = MovieGraphApp(uri, user, password)

    secili_film = None

    while True:
        print("\n--- MOVIE GRAPH MENU ---")
        print("1. Film Ara")
        print("2. Film Detayı Göster")
        print("3. Seçili Film için graph.json Oluştur")
        print("4. Çıkış")

        secim = input("Seçiminiz (1-4): ")

        if secim == '1':
            filmler = app.film_ara()
            if filmler:
                try:
                    sira = int(input("\nSeçmek istediğiniz filmin numarası: "))
                    if 1 <= sira <= len(filmler):
                        secili_film = filmler[sira - 1]['title']
                        print(f">> '{secili_film}' seçildi.")
                    else:
                        print("!! Geçersiz numara.")
                except ValueError:
                    print("!! Lütfen sayı giriniz.")

        elif secim == '2':
            if secili_film:
                app.film_detay_ve_json(secili_film)
            else:
                print("!! Önce 1. seçenekten bir film arayıp seçmelisiniz.")

        elif secim == '3':
            if secili_film:
                app.graph_json_olustur(secili_film)
            else:
                print("!! Önce bir film seçili olmalıdır.")

        elif secim == '4':
            print("Çıkış yapılıyor...")
            app.close()
            break
        else:
            print("!! Geçersiz seçim, tekrar deneyin.")


if __name__ == "__main__":
    main()
