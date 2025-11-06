# 📊 Estudio Cuantitativo de Hoteles en San Cristóbal

**Documento:** 09 - Estudio Cuantitativo de Hoteles
**Fecha:** 06 de Noviembre, 2025
**Versión:** 1.0

[← Volver al índice](../README.md)

---

## Tabla de Contenidos

1. [Objetivos del Estudio](#objetivos-del-estudio)
2. [Metodologías de Recolección de Datos](#metodologías-de-recolección-de-datos)
3. [Fuentes de Datos Disponibles](#fuentes-de-datos-disponibles)
4. [Código: Web Scraping](#código-web-scraping)
5. [Código: Análisis Cuantitativo](#código-análisis-cuantitativo)
6. [Código: Visualización de Datos](#código-visualización-de-datos)
7. [Variables a Analizar](#variables-a-analizar)
8. [Plan de Ejecución](#plan-de-ejecución)

---

## Objetivos del Estudio

### Objetivo General
Realizar un **análisis cuantitativo exhaustivo** del sector hotelero en San Cristóbal de las Casas para fundamentar decisiones sobre la plataforma de IA turística.

### Objetivos Específicos

1. **Inventario completo:**
   - Cuantificar número total de hoteles
   - Clasificar por categoría (económico, medio, premium)
   - Identificar ubicación geográfica

2. **Análisis de precios:**
   - Rango de precios por categoría
   - Precios promedio por temporada
   - Identificar outliers

3. **Capacidad hotelera:**
   - Número de habitaciones por hotel
   - Capacidad total de San Cristóbal
   - Distribución por zona

4. **Servicios y amenidades:**
   - Servicios más comunes
   - Diferenciadores competitivos
   - Gaps en el mercado

5. **Reputación online:**
   - Calificaciones promedio
   - Número de reseñas
   - Sentimiento de comentarios
   - Quejas recurrentes

6. **Disponibilidad y ocupación:**
   - Tasas de ocupación estimadas
   - Temporadas altas/bajas
   - Patrones de disponibilidad

7. **Competitividad:**
   - Comparativa de precio-calidad
   - Posicionamiento en plataformas
   - Share of voice online

---

## Metodologías de Recolección de Datos

### Metodología 1: Web Scraping (Automatizado) 🤖

**Ventajas:**
- ✅ Gran volumen de datos
- ✅ Actualización automática
- ✅ Datos estandarizados
- ✅ Análisis comparativo fácil
- ✅ Bajo costo

**Desventajas:**
- ⚠️ Consideraciones legales
- ⚠️ Requiere mantenimiento (cambios en sitios)
- ⚠️ Posible bloqueo por anti-bot
- ⚠️ Datos públicos únicamente

**Fuentes:**
- Booking.com
- Airbnb
- TripAdvisor
- Google Hotels
- Expedia
- Hotels.com

---

### Metodología 2: APIs Oficiales (Recomendado) 🔌

**Ventajas:**
- ✅ Legal y ético
- ✅ Datos confiables
- ✅ Actualizaciones garantizadas
- ✅ Documentación completa
- ✅ Soporte técnico

**Desventajas:**
- ⚠️ Costos de suscripción
- ⚠️ Límites de requests
- ⚠️ Datos limitados por términos

**APIs Disponibles:**
- **Booking.com API** (pago)
- **TripAdvisor Content API** (pago)
- **Google Places API** (freemium)
- **Amadeus Hotel API** (freemium)
- **Foursquare Places API** (freemium)

---

### Metodología 3: Encuestas Directas 📋

**Ventajas:**
- ✅ Datos precisos y actuales
- ✅ Información confidencial (ocupación real)
- ✅ Relación directa con hoteles
- ✅ Datos no públicos

**Desventajas:**
- ⚠️ Tiempo intensivo
- ⚠️ Tasa de respuesta baja
- ⚠️ Posible sesgo
- ⚠️ Difícil de escalar

**Implementación:**
- Google Forms / Typeform
- Entrevistas telefónicas
- Visitas presenciales
- Encuestas via email

---

### Metodología 4: Datos Gubernamentales 🏛️

**Fuentes:**
- **INEGI** (Instituto Nacional de Estadística)
- **SECTUR** (Secretaría de Turismo)
- **DATATUR** (Sistema de Información Turística)
- **Registro Estatal de Turismo**

**Ventajas:**
- ✅ Datos oficiales
- ✅ Gratuitos
- ✅ Confiables
- ✅ Históricos disponibles

**Desventajas:**
- ⚠️ Desactualizados (rezago de meses/años)
- ⚠️ Agregados (no detallados)
- ⚠️ Acceso limitado

---

### Metodología 5: Herramientas No-Code 🛠️

**Octoparse:**
- Scraping sin programar
- Templates para Booking, TripAdvisor
- Exportación a CSV/Excel
- Plan gratuito disponible

**Apify:**
- Scrapers pre-construidos
- Booking Scraper
- TripAdvisor Scraper
- Pago por uso

**Bright Data:**
- Web Scraper API
- Proxies rotativos
- Datos limpios y estructurados

---

## Fuentes de Datos Disponibles

### 1. Booking.com
**Datos disponibles:**
- Nombre del hotel
- Dirección y ubicación GPS
- Calificación (0-10)
- Número de reseñas
- Precios por noche (rangos)
- Tipos de habitación
- Amenidades (WiFi, estacionamiento, desayuno, etc.)
- Fotos
- Disponibilidad

**Volumen estimado:** 150-250 hoteles en San Cristóbal

---

### 2. Airbnb
**Datos disponibles:**
- Nombre de propiedad
- Ubicación (aproximada)
- Calificación (0-5)
- Número de reseñas
- Precio por noche
- Tipo (casa completa, habitación privada, compartida)
- Amenidades
- Políticas de cancelación
- Superhost status

**Volumen estimado:** 300-500 listings

---

### 3. TripAdvisor
**Datos disponibles:**
- Nombre del hotel
- Ranking local (#1, #2, etc.)
- Calificación (0-5)
- Número de reseñas
- Reseñas textuales completas
- Calificaciones por categoría:
  - Ubicación
  - Limpieza
  - Servicio
  - Calidad-precio
  - Instalaciones
- Rango de precios ($, $$, $$$, $$$$)
- Awards (Traveler's Choice, etc.)

**Ventaja:** Mejor para análisis de sentimiento

---

### 4. Google Hotels / Maps
**Datos disponibles:**
- Nombre y ubicación GPS exacta
- Calificación (0-5)
- Número de reseñas
- Reseñas de Google
- Fotos de usuarios
- Horarios de atención
- Sitio web y teléfono
- Preguntas frecuentes

**Ventaja:** API oficial (Google Places API)

---

## Código: Web Scraping

### Script 1: Scraper de Booking.com

```python
"""
Booking.com Scraper para San Cristóbal de las Casas
IMPORTANTE: Respetar robots.txt y términos de servicio
Usar con responsabilidad y considerar APIs oficiales
"""

import requests
from bs4 import BeautifulSoup
import pandas as pd
import time
import random
from datetime import datetime, timedelta

class BookingScraper:
    def __init__(self):
        self.base_url = "https://www.booking.com"
        self.headers = {
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
            'Accept-Language': 'es-MX,es;q=0.9',
        }
        self.session = requests.Session()

    def search_hotels(self, city="San Cristobal de las Casas",
                     check_in=None, check_out=None):
        """
        Busca hoteles en Booking.com

        Args:
            city: Ciudad a buscar
            check_in: Fecha de entrada (datetime)
            check_out: Fecha de salida (datetime)
        """

        # Fechas por defecto (próximos 7 días)
        if not check_in:
            check_in = datetime.now() + timedelta(days=7)
        if not check_out:
            check_out = check_in + timedelta(days=1)

        # Construir URL de búsqueda
        params = {
            'ss': city,
            'checkin': check_in.strftime('%Y-%m-%d'),
            'checkout': check_out.strftime('%Y-%m-%d'),
            'group_adults': 2,
            'group_children': 0,
            'no_rooms': 1,
        }

        search_url = f"{self.base_url}/searchresults.html"

        try:
            # Delay aleatorio para evitar bloqueos
            time.sleep(random.uniform(2, 5))

            response = self.session.get(
                search_url,
                params=params,
                headers=self.headers,
                timeout=30
            )

            if response.status_code == 200:
                return self.parse_results(response.text)
            else:
                print(f"Error: Status code {response.status_code}")
                return []

        except Exception as e:
            print(f"Error al hacer scraping: {str(e)}")
            return []

    def parse_results(self, html):
        """
        Parsea los resultados HTML de Booking
        """
        soup = BeautifulSoup(html, 'html.parser')
        hotels = []

        # NOTA: Los selectores CSS pueden cambiar con el tiempo
        # Este es un ejemplo ilustrativo
        hotel_cards = soup.select('[data-testid="property-card"]')

        for card in hotel_cards:
            try:
                hotel = {}

                # Nombre
                name_elem = card.select_one('[data-testid="title"]')
                hotel['name'] = name_elem.text.strip() if name_elem else None

                # Precio
                price_elem = card.select_one('[data-testid="price-and-discounted-price"]')
                if price_elem:
                    price_text = price_elem.text.strip()
                    # Extraer número del precio
                    import re
                    price_match = re.search(r'[\d,]+', price_text)
                    hotel['price'] = price_match.group(0) if price_match else None

                # Calificación
                rating_elem = card.select_one('[data-testid="review-score"]')
                hotel['rating'] = rating_elem.text.strip() if rating_elem else None

                # Número de reseñas
                reviews_elem = card.select_one('[data-testid="review-score-right-component"]')
                if reviews_elem:
                    reviews_text = reviews_elem.text.strip()
                    reviews_match = re.search(r'([\d,]+)\s+opiniones', reviews_text)
                    hotel['reviews_count'] = reviews_match.group(1) if reviews_match else None

                # URL
                link_elem = card.select_one('a[data-testid="title-link"]')
                hotel['url'] = self.base_url + link_elem['href'] if link_elem else None

                # Ubicación (si disponible)
                location_elem = card.select_one('[data-testid="address"]')
                hotel['location'] = location_elem.text.strip() if location_elem else None

                hotels.append(hotel)

            except Exception as e:
                print(f"Error parseando hotel: {str(e)}")
                continue

        return hotels

    def get_hotel_details(self, hotel_url):
        """
        Obtiene detalles adicionales de un hotel específico
        """
        try:
            time.sleep(random.uniform(3, 6))  # Delay mayor para detalles

            response = self.session.get(hotel_url, headers=self.headers, timeout=30)

            if response.status_code != 200:
                return {}

            soup = BeautifulSoup(response.text, 'html.parser')
            details = {}

            # Amenidades
            amenities_section = soup.select('[data-testid="property-most-popular-facilities-wrapper"]')
            if amenities_section:
                amenities = [a.text.strip() for a in amenities_section[0].select('div')]
                details['amenities'] = amenities

            # Descripción
            desc_elem = soup.select_one('[data-testid="property-description"]')
            details['description'] = desc_elem.text.strip() if desc_elem else None

            # Coordenadas GPS (si están en el mapa)
            map_elem = soup.select_one('[data-atlas-latlng]')
            if map_elem:
                coords = map_elem.get('data-atlas-latlng', '').split(',')
                if len(coords) == 2:
                    details['latitude'] = coords[0]
                    details['longitude'] = coords[1]

            return details

        except Exception as e:
            print(f"Error obteniendo detalles: {str(e)}")
            return {}

# Uso del scraper
if __name__ == "__main__":
    scraper = BookingScraper()

    print("Buscando hoteles en San Cristóbal de las Casas...")
    hotels = scraper.search_hotels()

    print(f"\nEncontrados {len(hotels)} hoteles")

    # Crear DataFrame
    df = pd.DataFrame(hotels)

    # Exportar a CSV
    df.to_csv('hoteles_san_cristobal_booking.csv', index=False, encoding='utf-8')
    print("\nDatos guardados en 'hoteles_san_cristobal_booking.csv'")

    # Mostrar primeros resultados
    print("\nPrimeros 5 hoteles:")
    print(df.head())
```

---

### Script 2: Scraper de TripAdvisor

```python
"""
TripAdvisor Scraper para análisis de reseñas
IMPORTANTE: Considerar TripAdvisor Content API como alternativa oficial
"""

import requests
from bs4 import BeautifulSoup
import pandas as pd
import time
import random

class TripAdvisorScraper:
    def __init__(self):
        self.base_url = "https://www.tripadvisor.com"
        self.headers = {
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
            'Accept-Language': 'es-MX,es;q=0.9',
        }

    def search_hotels(self, location="San_Cristobal_de_las_Casas"):
        """
        Busca hoteles en TripAdvisor
        """
        search_url = f"{self.base_url}/Hotels-g150802-{location}-Hotels.html"

        try:
            time.sleep(random.uniform(2, 5))

            response = requests.get(search_url, headers=self.headers, timeout=30)

            if response.status_code == 200:
                return self.parse_hotels(response.text)
            else:
                print(f"Error: {response.status_code}")
                return []

        except Exception as e:
            print(f"Error: {str(e)}")
            return []

    def parse_hotels(self, html):
        """
        Parsea listado de hoteles
        """
        soup = BeautifulSoup(html, 'html.parser')
        hotels = []

        # Los selectores pueden cambiar - esto es ilustrativo
        hotel_listings = soup.select('.listing')

        for listing in hotel_listings:
            try:
                hotel = {}

                # Nombre
                name_elem = listing.select_one('.listing_title')
                hotel['name'] = name_elem.text.strip() if name_elem else None

                # Ranking
                rank_elem = listing.select_one('.property_ranking')
                hotel['ranking'] = rank_elem.text.strip() if rank_elem else None

                # Calificación
                rating_elem = listing.select_one('.ui_bubble_rating')
                if rating_elem:
                    rating_class = rating_elem.get('class', [])
                    # Extraer número de rating de la clase
                    for c in rating_class:
                        if 'bubble_' in c:
                            rating = c.replace('bubble_', '')
                            hotel['rating'] = float(rating) / 10 if rating.isdigit() else None

                # Número de reseñas
                reviews_elem = listing.select_one('.reviewCount')
                if reviews_elem:
                    import re
                    reviews_text = reviews_elem.text
                    match = re.search(r'([\d,]+)', reviews_text)
                    hotel['reviews_count'] = match.group(1) if match else None

                # URL
                link_elem = listing.select_one('a.property_title')
                hotel['url'] = self.base_url + link_elem['href'] if link_elem else None

                # Rango de precio
                price_elem = listing.select_one('.price')
                hotel['price_range'] = price_elem.text.strip() if price_elem else None

                hotels.append(hotel)

            except Exception as e:
                print(f"Error parseando: {str(e)}")
                continue

        return hotels

    def get_reviews(self, hotel_url, max_reviews=50):
        """
        Obtiene reseñas de un hotel específico
        """
        reviews = []

        try:
            time.sleep(random.uniform(3, 6))

            response = requests.get(hotel_url, headers=self.headers, timeout=30)

            if response.status_code != 200:
                return reviews

            soup = BeautifulSoup(response.text, 'html.parser')

            review_cards = soup.select('.review-container')[:max_reviews]

            for card in review_cards:
                try:
                    review = {}

                    # Título
                    title_elem = card.select_one('.quote')
                    review['title'] = title_elem.text.strip() if title_elem else None

                    # Texto completo
                    text_elem = card.select_one('.entry')
                    review['text'] = text_elem.text.strip() if text_elem else None

                    # Calificación
                    rating_elem = card.select_one('.ui_bubble_rating')
                    if rating_elem:
                        rating_class = rating_elem.get('class', [])
                        for c in rating_class:
                            if 'bubble_' in c:
                                rating = c.replace('bubble_', '')
                                review['rating'] = float(rating) / 10 if rating.isdigit() else None

                    # Fecha
                    date_elem = card.select_one('.ratingDate')
                    review['date'] = date_elem.get('title', '') if date_elem else None

                    # Autor
                    author_elem = card.select_one('.info_text')
                    review['author'] = author_elem.text.strip() if author_elem else None

                    reviews.append(review)

                except Exception as e:
                    print(f"Error parseando reseña: {str(e)}")
                    continue

            return reviews

        except Exception as e:
            print(f"Error obteniendo reseñas: {str(e)}")
            return reviews

# Uso
if __name__ == "__main__":
    scraper = TripAdvisorScraper()

    print("Buscando hoteles en TripAdvisor...")
    hotels = scraper.search_hotels()

    print(f"\nEncontrados {len(hotels)} hoteles")

    # Guardar datos
    df = pd.DataFrame(hotels)
    df.to_csv('hoteles_san_cristobal_tripadvisor.csv', index=False, encoding='utf-8')

    print("\nDatos guardados")
```

---

### Script 3: Google Places API (Recomendado) ✅

```python
"""
Google Places API - Método oficial y legal
Requiere API key de Google Cloud Platform
"""

import googlemaps
import pandas as pd
import time

class GooglePlacesHotelScraper:
    def __init__(self, api_key):
        """
        Args:
            api_key: Tu API key de Google Cloud Platform
        """
        self.gmaps = googlemaps.Client(key=api_key)

    def search_hotels(self, location="San Cristóbal de las Casas, Chiapas",
                     radius=10000):
        """
        Busca hoteles usando Google Places API

        Args:
            location: Ciudad o coordenadas
            radius: Radio de búsqueda en metros
        """

        # Primero, geocodificar la ubicación
        geocode_result = self.gmaps.geocode(location)

        if not geocode_result:
            print("No se pudo geocodificar la ubicación")
            return []

        lat_lng = geocode_result[0]['geometry']['location']
        print(f"Buscando hoteles cerca de: {lat_lng}")

        hotels = []

        # Buscar lugares tipo 'lodging' (alojamiento)
        places_result = self.gmaps.places_nearby(
            location=lat_lng,
            radius=radius,
            type='lodging'
        )

        # Procesar resultados
        for place in places_result.get('results', []):
            hotel = {
                'place_id': place.get('place_id'),
                'name': place.get('name'),
                'address': place.get('vicinity'),
                'rating': place.get('rating'),
                'user_ratings_total': place.get('user_ratings_total'),
                'latitude': place['geometry']['location']['lat'],
                'longitude': place['geometry']['location']['lng'],
                'types': ', '.join(place.get('types', [])),
                'price_level': place.get('price_level'),  # 0-4 scale
            }

            # Obtener detalles adicionales
            details = self.get_place_details(place['place_id'])
            hotel.update(details)

            hotels.append(hotel)

            # Delay para respetar rate limits
            time.sleep(0.1)

        # Manejar paginación si hay más resultados
        next_page_token = places_result.get('next_page_token')

        while next_page_token:
            time.sleep(2)  # Token tarda en activarse

            places_result = self.gmaps.places_nearby(
                page_token=next_page_token
            )

            for place in places_result.get('results', []):
                hotel = {
                    'place_id': place.get('place_id'),
                    'name': place.get('name'),
                    'address': place.get('vicinity'),
                    'rating': place.get('rating'),
                    'user_ratings_total': place.get('user_ratings_total'),
                    'latitude': place['geometry']['location']['lat'],
                    'longitude': place['geometry']['location']['lng'],
                    'types': ', '.join(place.get('types', [])),
                    'price_level': place.get('price_level'),
                }

                details = self.get_place_details(place['place_id'])
                hotel.update(details)

                hotels.append(hotel)
                time.sleep(0.1)

            next_page_token = places_result.get('next_page_token')

        return hotels

    def get_place_details(self, place_id):
        """
        Obtiene detalles adicionales de un lugar
        """
        try:
            details = self.gmaps.place(
                place_id=place_id,
                fields=[
                    'name', 'formatted_address', 'formatted_phone_number',
                    'website', 'opening_hours', 'price_level', 'rating',
                    'review', 'user_ratings_total', 'url'
                ]
            )

            result = details.get('result', {})

            return {
                'phone': result.get('formatted_phone_number'),
                'website': result.get('website'),
                'google_maps_url': result.get('url'),
                'is_open_now': result.get('opening_hours', {}).get('open_now'),
            }

        except Exception as e:
            print(f"Error obteniendo detalles: {str(e)}")
            return {}

    def get_reviews(self, place_id):
        """
        Obtiene reseñas de un lugar
        """
        try:
            details = self.gmaps.place(
                place_id=place_id,
                fields=['review']
            )

            reviews = details.get('result', {}).get('reviews', [])

            processed_reviews = []
            for review in reviews:
                processed_reviews.append({
                    'author': review.get('author_name'),
                    'rating': review.get('rating'),
                    'text': review.get('text'),
                    'time': review.get('time'),
                    'language': review.get('language'),
                })

            return processed_reviews

        except Exception as e:
            print(f"Error obteniendo reseñas: {str(e)}")
            return []

# Uso
if __name__ == "__main__":
    # IMPORTANTE: Reemplazar con tu API key real
    API_KEY = "TU_API_KEY_AQUI"

    scraper = GooglePlacesHotelScraper(API_KEY)

    print("Buscando hoteles en San Cristóbal...")
    hotels = scraper.search_hotels()

    print(f"\nEncontrados {len(hotels)} hoteles")

    # Guardar a CSV
    df = pd.DataFrame(hotels)
    df.to_csv('hoteles_san_cristobal_google.csv', index=False, encoding='utf-8')

    print("\nDatos guardados en 'hoteles_san_cristobal_google.csv'")
    print("\nPrimeros 5 hoteles:")
    print(df[['name', 'rating', 'user_ratings_total', 'price_level']].head())
```

---

## Código: Análisis Cuantitativo

```python
"""
Análisis Cuantitativo de Hoteles
Script para analizar datos recopilados
"""

import pandas as pd
import numpy as np
from scipy import stats
import matplotlib.pyplot as plt
import seaborn as sns

class HotelAnalyzer:
    def __init__(self, csv_file):
        """
        Args:
            csv_file: Archivo CSV con datos de hoteles
        """
        self.df = pd.read_csv(csv_file)
        self.clean_data()

    def clean_data(self):
        """Limpieza de datos"""
        # Convertir tipos de datos
        if 'price' in self.df.columns:
            # Limpiar precio (eliminar comas, signos de moneda)
            self.df['price'] = self.df['price'].astype(str).str.replace(',', '')
            self.df['price'] = pd.to_numeric(self.df['price'], errors='coerce')

        if 'rating' in self.df.columns:
            self.df['rating'] = pd.to_numeric(self.df['rating'], errors='coerce')

        if 'reviews_count' in self.df.columns:
            self.df['reviews_count'] = self.df['reviews_count'].astype(str).str.replace(',', '')
            self.df['reviews_count'] = pd.to_numeric(self.df['reviews_count'], errors='coerce')

        # Eliminar duplicados
        self.df.drop_duplicates(subset=['name'], inplace=True)

        print(f"Datos limpios: {len(self.df)} hoteles")

    def estadisticas_descriptivas(self):
        """Calcula estadísticas descriptivas"""
        print("="*60)
        print("ESTADÍSTICAS DESCRIPTIVAS")
        print("="*60)

        # Total de hoteles
        print(f"\nTotal de hoteles: {len(self.df)}")

        # Estadísticas de precios
        if 'price' in self.df.columns:
            print("\n--- PRECIOS ---")
            print(f"Precio promedio: ${self.df['price'].mean():.2f} MXN")
            print(f"Precio mediano: ${self.df['price'].median():.2f} MXN")
            print(f"Precio mínimo: ${self.df['price'].min():.2f} MXN")
            print(f"Precio máximo: ${self.df['price'].max():.2f} MXN")
            print(f"Desviación estándar: ${self.df['price'].std():.2f} MXN")

            # Cuartiles
            q1 = self.df['price'].quantile(0.25)
            q3 = self.df['price'].quantile(0.75)
            print(f"Q1 (25%): ${q1:.2f} MXN")
            print(f"Q3 (75%): ${q3:.2f} MXN")
            print(f"IQR: ${q3 - q1:.2f} MXN")

        # Estadísticas de calificaciones
        if 'rating' in self.df.columns:
            print("\n--- CALIFICACIONES ---")
            print(f"Calificación promedio: {self.df['rating'].mean():.2f}")
            print(f"Calificación mediana: {self.df['rating'].median():.2f}")
            print(f"Calificación mínima: {self.df['rating'].min():.2f}")
            print(f"Calificación máxima: {self.df['rating'].max():.2f}")

        # Estadísticas de reseñas
        if 'reviews_count' in self.df.columns:
            print("\n--- RESEÑAS ---")
            print(f"Promedio de reseñas por hotel: {self.df['reviews_count'].mean():.0f}")
            print(f"Mediana de reseñas: {self.df['reviews_count'].median():.0f}")
            print(f"Máximo de reseñas: {self.df['reviews_count'].max():.0f}")
            print(f"Total de reseñas: {self.df['reviews_count'].sum():.0f}")

        return self.df.describe()

    def segmentacion_por_precio(self):
        """Segmenta hoteles por rango de precio"""
        if 'price' not in self.df.columns:
            print("No hay datos de precios")
            return None

        # Definir rangos
        bins = [0, 800, 1500, 2500, float('inf')]
        labels = ['Económico', 'Medio', 'Medio-Alto', 'Premium']

        self.df['segment'] = pd.cut(self.df['price'], bins=bins, labels=labels)

        print("\n" + "="*60)
        print("SEGMENTACIÓN POR PRECIO")
        print("="*60)

        segmentation = self.df.groupby('segment').agg({
            'name': 'count',
            'price': ['mean', 'min', 'max'],
            'rating': 'mean'
        }).round(2)

        segmentation.columns = ['Cantidad', 'Precio Promedio', 'Precio Min', 'Precio Max', 'Rating Promedio']

        print("\n", segmentation)

        return segmentation

    def analisis_correlacion(self):
        """Analiza correlaciones entre variables"""
        print("\n" + "="*60)
        print("ANÁLISIS DE CORRELACIÓN")
        print("="*60)

        # Seleccionar columnas numéricas
        numeric_cols = self.df.select_dtypes(include=[np.number]).columns.tolist()

        if len(numeric_cols) < 2:
            print("No hay suficientes variables numéricas")
            return None

        # Matriz de correlación
        corr_matrix = self.df[numeric_cols].corr()

        print("\nMatriz de correlación:")
        print(corr_matrix)

        # Correlaciones específicas de interés
        if 'price' in numeric_cols and 'rating' in numeric_cols:
            correlation = self.df['price'].corr(self.df['rating'])
            print(f"\nCorrelación precio-rating: {correlation:.3f}")

            if abs(correlation) < 0.3:
                print("→ Correlación débil")
            elif abs(correlation) < 0.7:
                print("→ Correlación moderada")
            else:
                print("→ Correlación fuerte")

        return corr_matrix

    def identificar_outliers(self):
        """Identifica hoteles outliers (atípicos)"""
        print("\n" + "="*60)
        print("IDENTIFICACIÓN DE OUTLIERS")
        print("="*60)

        if 'price' not in self.df.columns:
            return None

        # Método IQR
        Q1 = self.df['price'].quantile(0.25)
        Q3 = self.df['price'].quantile(0.75)
        IQR = Q3 - Q1

        lower_bound = Q1 - 1.5 * IQR
        upper_bound = Q3 + 1.5 * IQR

        outliers = self.df[
            (self.df['price'] < lower_bound) |
            (self.df['price'] > upper_bound)
        ]

        print(f"\nHoteles con precios atípicos: {len(outliers)}")

        if len(outliers) > 0:
            print("\nHoteles más caros:")
            print(outliers.nlargest(5, 'price')[['name', 'price', 'rating']])

            print("\nHoteles más económicos:")
            print(outliers.nsmallest(5, 'price')[['name', 'price', 'rating']])

        return outliers

    def top_hoteles(self, n=10, by='rating'):
        """Muestra top N hoteles"""
        print("\n" + "="*60)
        print(f"TOP {n} HOTELES POR {by.upper()}")
        print("="*60)

        if by not in self.df.columns:
            print(f"Columna '{by}' no encontrada")
            return None

        top = self.df.nlargest(n, by)[['name', 'price', 'rating', 'reviews_count']]
        print("\n", top.to_string(index=False))

        return top

    def analisis_competitivo(self):
        """Análisis de posicionamiento competitivo"""
        print("\n" + "="*60)
        print("ANÁLISIS COMPETITIVO (Precio vs Calidad)")
        print("="*60)

        if 'price' not in self.df.columns or 'rating' not in self.df.columns:
            return None

        # Clasificar en cuadrantes
        median_price = self.df['price'].median()
        median_rating = self.df['rating'].median()

        def classify_quadrant(row):
            if row['price'] >= median_price and row['rating'] >= median_rating:
                return 'Premium (Alto precio, Alta calidad)'
            elif row['price'] < median_price and row['rating'] >= median_rating:
                return 'Valor (Bajo precio, Alta calidad)'
            elif row['price'] >= median_price and row['rating'] < median_rating:
                return 'Sobreprecio (Alto precio, Baja calidad)'
            else:
                return 'Económico (Bajo precio, Baja calidad)'

        self.df['competitive_position'] = self.df.apply(classify_quadrant, axis=1)

        position_count = self.df['competitive_position'].value_counts()

        print("\nDistribución por posicionamiento:")
        print(position_count)

        # Mejores oportunidades (valor)
        valor = self.df[self.df['competitive_position'] == 'Valor (Bajo precio, Alta calidad)']

        if len(valor) > 0:
            print(f"\n🌟 Hoteles con mejor relación precio-calidad: {len(valor)}")
            print(valor.nlargest(5, 'rating')[['name', 'price', 'rating']])

        return position_count

# Uso
if __name__ == "__main__":
    # Cargar datos
    analyzer = HotelAnalyzer('hoteles_san_cristobal_google.csv')

    # Ejecutar análisis
    print("\n")
    analyzer.estadisticas_descriptivas()
    analyzer.segmentacion_por_precio()
    analyzer.analisis_correlacion()
    analyzer.identificar_outliers()
    analyzer.top_hoteles(n=10, by='rating')
    analyzer.analisis_competitivo()

    print("\n✅ Análisis completado")
```

---

## Código: Visualización de Datos

```python
"""
Visualización de Datos de Hoteles
Genera gráficos y dashboards
"""

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
import plotly.graph_objects as go
from plotly.subplots import make_subplots

# Configurar estilo
sns.set_style("whitegrid")
plt.rcParams['figure.figsize'] = (12, 6)

class HotelVisualizer:
    def __init__(self, csv_file):
        self.df = pd.read_csv(csv_file)
        self.clean_data()

    def clean_data(self):
        """Limpieza básica"""
        if 'price' in self.df.columns:
            self.df['price'] = pd.to_numeric(self.df['price'], errors='coerce')
        if 'rating' in self.df.columns:
            self.df['rating'] = pd.to_numeric(self.df['rating'], errors='coerce')

    def distribucion_precios(self):
        """Histograma de distribución de precios"""
        if 'price' not in self.df.columns:
            return

        fig, axes = plt.subplots(1, 2, figsize=(15, 5))

        # Histograma
        axes[0].hist(self.df['price'].dropna(), bins=30, edgecolor='black', alpha=0.7)
        axes[0].set_xlabel('Precio por noche (MXN)')
        axes[0].set_ylabel('Frecuencia')
        axes[0].set_title('Distribución de Precios de Hoteles')
        axes[0].axvline(self.df['price'].mean(), color='red', linestyle='--',
                        label=f'Media: ${self.df["price"].mean():.0f}')
        axes[0].axvline(self.df['price'].median(), color='green', linestyle='--',
                        label=f'Mediana: ${self.df["price"].median():.0f}')
        axes[0].legend()

        # Boxplot
        axes[1].boxplot(self.df['price'].dropna(), vert=True)
        axes[1].set_ylabel('Precio (MXN)')
        axes[1].set_title('Boxplot de Precios')
        axes[1].grid(axis='y', alpha=0.3)

        plt.tight_layout()
        plt.savefig('distribucion_precios.png', dpi=300, bbox_inches='tight')
        print("✅ Gráfico guardado: distribucion_precios.png")
        plt.show()

    def scatter_precio_rating(self):
        """Scatter plot precio vs rating"""
        if 'price' not in self.df.columns or 'rating' not in self.df.columns:
            return

        plt.figure(figsize=(12, 6))

        # Crear scatter plot
        scatter = plt.scatter(
            self.df['price'],
            self.df['rating'],
            s=100,
            alpha=0.6,
            c=self.df['rating'],
            cmap='viridis',
            edgecolors='black',
            linewidth=0.5
        )

        plt.colorbar(scatter, label='Rating')
        plt.xlabel('Precio por noche (MXN)', fontsize=12)
        plt.ylabel('Calificación', fontsize=12)
        plt.title('Relación Precio vs Calidad', fontsize=14, fontweight='bold')
        plt.grid(alpha=0.3)

        # Línea de tendencia
        z = np.polyfit(self.df['price'].dropna(), self.df['rating'].dropna(), 1)
        p = np.poly1d(z)
        plt.plot(self.df['price'], p(self.df['price']), "r--", alpha=0.8, label='Tendencia')
        plt.legend()

        plt.tight_layout()
        plt.savefig('precio_vs_rating.png', dpi=300, bbox_inches='tight')
        print("✅ Gráfico guardado: precio_vs_rating.png")
        plt.show()

    def top_hoteles_bar(self, n=15):
        """Gráfico de barras con top hoteles"""
        if 'rating' not in self.df.columns:
            return

        top = self.df.nlargest(n, 'rating')[['name', 'rating', 'price']].copy()

        fig, ax = plt.subplots(figsize=(12, 8))

        bars = ax.barh(range(len(top)), top['rating'], color='steelblue', edgecolor='black')

        # Colorear según precio si disponible
        if 'price' in top.columns:
            colors = plt.cm.RdYlGn_r(top['price'] / top['price'].max())
            for bar, color in zip(bars, colors):
                bar.set_color(color)

        ax.set_yticks(range(len(top)))
        ax.set_yticklabels(top['name'], fontsize=10)
        ax.set_xlabel('Calificación', fontsize=12)
        ax.set_title(f'Top {n} Hoteles por Calificación', fontsize=14, fontweight='bold')
        ax.invert_yaxis()
        ax.grid(axis='x', alpha=0.3)

        plt.tight_layout()
        plt.savefig('top_hoteles.png', dpi=300, bbox_inches='tight')
        print("✅ Gráfico guardado: top_hoteles.png")
        plt.show()

    def mapa_hoteles(self):
        """Mapa interactivo de hoteles"""
        if 'latitude' not in self.df.columns or 'longitude' not in self.df.columns:
            print("No hay datos de ubicación")
            return

        # Crear mapa con Plotly
        fig = px.scatter_mapbox(
            self.df,
            lat='latitude',
            lon='longitude',
            hover_name='name',
            hover_data={
                'price': ':$.0f MXN',
                'rating': ':.1f',
                'latitude': False,
                'longitude': False
            },
            color='rating',
            size='reviews_count' if 'reviews_count' in self.df.columns else None,
            color_continuous_scale='Viridis',
            zoom=13,
            height=600,
            title='Mapa de Hoteles en San Cristóbal de las Casas'
        )

        fig.update_layout(mapbox_style="open-street-map")
        fig.update_layout(margin={"r":0,"t":40,"l":0,"b":0})

        fig.write_html('mapa_hoteles.html')
        print("✅ Mapa interactivo guardado: mapa_hoteles.html")
        fig.show()

    def dashboard_completo(self):
        """Dashboard interactivo con Plotly"""
        fig = make_subplots(
            rows=2, cols=2,
            subplot_titles=(
                'Distribución de Precios',
                'Distribución de Calificaciones',
                'Precio vs Rating',
                'Top 10 Hoteles'
            ),
            specs=[
                [{'type': 'histogram'}, {'type': 'histogram'}],
                [{'type': 'scatter'}, {'type': 'bar'}]
            ]
        )

        # Histograma de precios
        if 'price' in self.df.columns:
            fig.add_trace(
                go.Histogram(x=self.df['price'], name='Precio', marker_color='steelblue'),
                row=1, col=1
            )

        # Histograma de ratings
        if 'rating' in self.df.columns:
            fig.add_trace(
                go.Histogram(x=self.df['rating'], name='Rating', marker_color='coral'),
                row=1, col=2
            )

        # Scatter precio vs rating
        if 'price' in self.df.columns and 'rating' in self.df.columns:
            fig.add_trace(
                go.Scatter(
                    x=self.df['price'],
                    y=self.df['rating'],
                    mode='markers',
                    name='Hoteles',
                    marker=dict(size=8, color=self.df['rating'], colorscale='Viridis'),
                    text=self.df['name'],
                    hovertemplate='<b>%{text}</b><br>Precio: $%{x}<br>Rating: %{y}<extra></extra>'
                ),
                row=2, col=1
            )

        # Top 10 hoteles
        if 'rating' in self.df.columns:
            top10 = self.df.nlargest(10, 'rating')
            fig.add_trace(
                go.Bar(
                    y=top10['name'],
                    x=top10['rating'],
                    orientation='h',
                    name='Top 10',
                    marker_color='lightgreen'
                ),
                row=2, col=2
            )

        fig.update_layout(
            title_text="Dashboard de Análisis de Hoteles - San Cristóbal",
            showlegend=False,
            height=800
        )

        fig.write_html('dashboard_hoteles.html')
        print("✅ Dashboard guardado: dashboard_hoteles.html")
        fig.show()

# Uso
if __name__ == "__main__":
    viz = HotelVisualizer('hoteles_san_cristobal_google.csv')

    print("Generando visualizaciones...")

    viz.distribucion_precios()
    viz.scatter_precio_rating()
    viz.top_hoteles_bar(n=15)
    viz.mapa_hoteles()
    viz.dashboard_completo()

    print("\n✅ Todas las visualizaciones generadas")
```

---

## Variables a Analizar

### Variables Cuantitativas

| Variable | Tipo | Descripción | Fuente |
|----------|------|-------------|--------|
| **precio_noche** | Continua | Precio por noche en MXN | Booking, Google |
| **calificacion** | Continua | Rating 0-5 o 0-10 | Todas |
| **num_resenas** | Discreta | Cantidad de reseñas | Todas |
| **num_habitaciones** | Discreta | Total de habitaciones | Encuesta directa |
| **capacidad_huespedes** | Discreta | Capacidad máxima | Booking |
| **años_operacion** | Discreta | Antigüedad del hotel | Encuesta/web |
| **distancia_centro** | Continua | Km al centro histórico | Google Maps |
| **precio_temporada_alta** | Continua | Precio en diciembre | Booking |
| **precio_temporada_baja** | Continua | Precio en mayo | Booking |
| **ocupacion_estimada** | Continua | % ocupación | Encuesta |

### Variables Cualitativas

| Variable | Tipo | Valores | Fuente |
|----------|------|---------|--------|
| **categoria** | Ordinal | Económico, Medio, Premium | Derivada de precio |
| **zona** | Nominal | Centro, Norte, Sur, Periférica | GPS |
| **tipo** | Nominal | Hotel, Hostal, B&B, Boutique | Clasificación manual |
| **tiene_wifi** | Binaria | Sí/No | Amenidades |
| **tiene_estacionamiento** | Binaria | Sí/No | Amenidades |
| **incluye_desayuno** | Binaria | Sí/No | Amenidades |
| **acepta_mascotas** | Binaria | Sí/No | Políticas |
| **tiene_restaurant** | Binaria | Sí/No | Servicios |
| **tiene_spa** | Binaria | Sí/No | Servicios |

---

## Plan de Ejecución

### Semana 1: Preparación
- [ ] Decidir metodología principal (Google Places API recomendado)
- [ ] Obtener API keys necesarias
- [ ] Configurar entorno de desarrollo (Python, librerías)
- [ ] Preparar template de encuesta (si se usa)

### Semana 2: Recolección de Datos
- [ ] Ejecutar scraping/API calls
- [ ] Recopilar datos de 3+ fuentes
- [ ] Realizar encuestas (10-20 hoteles mínimo)
- [ ] Validar calidad de datos

### Semana 3: Limpieza y Procesamiento
- [ ] Limpiar datos (duplicados, outliers, missing values)
- [ ] Estandarizar formatos
- [ ] Crear variables derivadas
- [ ] Integrar datos de múltiples fuentes

### Semana 4: Análisis y Visualización
- [ ] Ejecutar análisis estadístico
- [ ] Generar visualizaciones
- [ ] Crear dashboard interactivo
- [ ] Documentar hallazgos

### Semana 5: Reportes
- [ ] Escribir reporte ejecutivo
- [ ] Crear presentación
- [ ] Preparar dataset para uso en plataforma IA

---

## Consideraciones Legales y Éticas

### ✅ Recomendaciones

1. **Preferir APIs oficiales** sobre web scraping
2. **Respetar robots.txt** de los sitios web
3. **No sobrecargar servidores** (rate limiting)
4. **Datos públicos únicamente** (no información privada)
5. **Atribución correcta** de fuentes de datos
6. **Uso responsable** de la información

### ⚠️ Advertencias

- **Booking.com** no tiene API pública (scraping en área gris legal)
- **TripAdvisor** tiene API de pago (preferirla al scraping)
- **Google Places** es la opción más legal y confiable
- **Consultar términos de servicio** de cada plataforma antes de scraping

---

## Entregables del Estudio

1. **Dataset consolidado** (CSV/Excel)
   - Mínimo 100 hoteles
   - 20+ variables por hotel

2. **Reporte de análisis** (PDF)
   - Estadísticas descriptivas
   - Insights clave
   - Recomendaciones

3. **Visualizaciones** (PNG/HTML)
   - Gráficos estáticos
   - Dashboard interactivo
   - Mapa de hoteles

4. **Código fuente** (Python)
   - Scripts de recolección
   - Scripts de análisis
   - Documentado y comentado

5. **Presentación ejecutiva** (PDF/PPT)
   - Hallazgos principales
   - Visualizaciones clave
   - Recomendaciones estratégicas

---

[← Volver al índice](../README.md)
