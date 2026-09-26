Last updated: September 26, 2026

# Motivation
The Dockerfile stored in the Widukind42/Docker_ytdlp_alpine repository uses various ‘ingredients’ from other projects. It is therefore necessary to monitor the individual ingredients in order to determine whether it would be advisable to rebuild the image generated from the Dockerfile. Since I haven't found an easy way to automatically generate this information from the repository—for example, using a workflow—I decided to collect and analyze this information using a local Bash script. In the process, I discovered that GitHub and Docker Hub provide some information in the form of JSON files. Querying these JSON files seems to me to be the easiest way. I hope I've identified the right information for my needs. Hopefully, I'll figure that out over time. I'm downloading the files to my computer first so I can "play around" with the information without having to retrieve the same data every time.

# My Bash Scripts
I run these scripts locally on my PC. Therefore I just show them here only as part of the wiki.
## json_auswerten.sh

```
#!/bin/bash
#Strict Mode
#Quelle: http://redsymbol.net/articles/unofficial-bash-strict-mode/
set -euo pipefail
IFS=$'\n\t'

#Parameter Flags
FLAG_JSON_EINLESEN=false
FLAG_INVENTORIES_EINLESEN=false
FLAG_VERBOSE=false

#CURL-BEFEHL
CURLBEFEHLARRAY=("curl" "-fSsL")

#URLs
WIDUKINDALPINE_URL="https://api.github.com/repos/widukind42/Docker_ytdlp_alpine"
WIDUKINDDEBIAN_URL="https://api.github.com/repos/widukind42/Docker_ytdlp_debian"
YTDLP_REPOSITORY_URL="https://api.github.com/repos/yt-dlp/yt-dlp/releases/latest"
ALPINE_REPOSITORY_URL="https://hub.docker.com/v2/repositories/library/alpine/tags?page=1&page_size=100"
PYTHON_ON_DEBIAN_REPOSITORY_URL="https://hub.docker.com/v2/repositories/library/python/tags?page=1&page_size=100"
DENO_ON_DEBIAN_REPOSITORY_URL="https://hub.docker.com/v2/repositories/denoland/deno/tags?page=1&page_size=100"
FFMPEG_ON_DEBIAN_REPOSITORY_URL="https://hub.docker.com/v2/repositories/mwader/static-ffmpeg/tags?page=1&page_size=100"
CURL_CFFI_REPOSITORY_URL="https://pypi.org/pypi/curl-cffi/json"
YTDLP_EJS_REPOSITORY_URL="https://pypi.org/pypi/yt-dlp-ejs/json"
DEBIAN_INVENTORY_URL="https://raw.githubusercontent.com/Widukind42/Docker_ytdlp_debian/main/PackageInventory.md"
ALPINE_INVENTORY_URL="https://raw.githubusercontent.com/Widukind42/Docker_ytdlp_alpine/main/PackageInventory.md"

#JSON-Ausgabedateien
JSONAUSGABEVERZEICHNIS="./json_Dateien/"
WIDUKINDALPINE_JSON="ytdlpalpine.json"
WIDUKINDDEBIAN_JSON="ytdldebian.json"
YTDLP_JSON="ytdl.json"
ALPINE_JSON="alpine.json"
PYTHON_ON_DEBIAN_JSON="python.json"
DENO_ON_DEBIAN_JSON="deno.json"
FFMPEG_ON_DEBIAN_JSON="ffmpeg.json"
CURL_CFFI_JSON="curl_cffi.json"
YTDLP_EJS_JSON="ytdlp_ejs.json"
#Inventories Ausgabedateien
INVENTORIESAUSGABEVERZEICHNIS="./Inventories/"
DEBIAN_INVENTORY_MD="DebianPackageInventory.md"
ALPINE_INVENTORY_MD="AlpinePackageInventory.md"


# Variablen zur Weiterverarbeitung
WIDUKINDALPINE_DATESTRING=""
declare WIDUKINDALPINE_TIMESTAMP
WIDUKINDDEBIAN_DATESTRING=""
declare WIDUKINDDEBIAN_TIMESTAMP
YTDLP_DATESTRING=""
declare YTDLP_TIMESTAMP
CURL_CFFI_DATESTRING=""
declare CURL_CFFI_TIMESTAMP
YTDLP_EJS_DATESTRING=""
declare YTDLP_EJS_TIMESTAMP
YTDLP_EJS_VERSION=""
CURL_CFFI_VERSION=""


#YQ-Parameter-String
WIDUKINDALPINE_YQPARAMETERSTRING='.pushed_at
                                   | @tsv
                                   '
#Python on Debian Projekt
WIDUKINDDEBIAN_YQPARAMETERSTRING='.pushed_at
                                   | @tsv
                                   '

# yt-dlp Version
YTDLP_YQPARAMETERSTRING='.tag_name
                        | @tsv
                        '
#pypi.org  Projekte
# Das Datum des Elements [0] ist in der Regel nur um Sekunden abweichend vom letzten element. Daher nehme ich das erste Element
#Beispiel, falls ich das noch einmal vergleichen möchte
# CURL_CFFI_YQPARAMETERSTRING=' [.info.version,
#                                [.releases[.info.version][]
#                                 | .upload_time_iso_8601
#                                 ] | max,
#                                .releases[.info.version][0]
#                                 | .upload_time_iso_8601
#                              ]
#                            '

CURL_CFFI_YQPARAMETERSTRING=' [.info.version,
                                 .releases[.info.version][0]
                                 | .upload_time_iso_8601
                              ]
                            | @tsv
                            '
# identisch, aber ich lasse das bewusst doppelt
YTDLP_EJS_YQPARAMETERSTRING=' [.info.version,
                                .releases[.info.version][0]
                                 | .upload_time_iso_8601
                              ]
                            | @tsv
                            '

# Zu Alpine werden die Versionen 3, 3.2, 3.24 und höher sowie 3.3 per regexp zugelassen. Aktuell ist 3.24 im Einsatz
ALPINE_YQPARAMETERSTRING=' .results[]
                         | select(.name | test("^3$|^3\.[2|3]$|^3.[2|3][456789].*"))
                         | [.name, .last_updated]
                         | @tsv
                         '
                        #| select(.last_updated > "2026-01-01T00:00:00Z") Um alte einträge zu unterdrücken kann diese diese Abrage eingefügt werden.

# Das aktuelle debian Release heißt trixie, daher frage ich hier nur diesen String ab
# Das aktuelle debian release heißt trixie. das vorherige bookworm. Ich möchte das alte ausblenden aber ein neues sehen, wenn es erscheint
# Das aktuelle python release ist 3.14. ich möchte alle neuen sehen und die aktuellen
PYTHON_YQPARAMETERSTRING=' .results[]
                         | select(.name | contains("slim"))
                         | select(.name | contains("bookworm") | not)
                         | select(.name | test("^[3|4]$|^3\.2.*$|^3.1[456789].*"))
                         | [.name, .last_updated]
                         | @tsv
                         '
# Das aktuelle Deno
#2.7.14 lasse ich drin, weil es in Alpine aktiv ist
DENO_YQPARAMETERSTRING=' .results[]
                       | select(.name | contains("bin"))
                       | select(.name | test("^bin-2\.7\.1[0123].*") | not )
                       | [.name, .last_updated]
                       | @tsv
                       '
# Zu ffmpeg
FFMPEG_YQPARAMETERSTRING=' .results[]
                         | select(.name | test("^9$|^9\.[0-9].*$"))
                         | [.name, .last_updated]
                         | @tsv
                         '

FLAG_ACTION_MERKER=false

# Inventory-Dateien einlesen und Variablen definieren und füllen
# Pfad zur Datei

# Basisverzeichnis des Skripts (für relative Pfade)
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Pfad zur Datei (relativ zum Skriptverzeichnis)
INVENTORY_FILE="read_inventory.sh"
SETFLAGREADINVENTORYPATH="${SCRIPT_DIR}/${INVENTORY_FILE}"

# Prüfe, ob der Pfad eine reguläre Datei ist (kein Symlink/Verzeichnis)
if [[ -f "$SETFLAGREADINVENTORYPATH" && ! -L "$SETFLAGREADINVENTORYPATH" ]]; then
    # Prüfe Leseberechtigung
    if [[ -r "$SETFLAGREADINVENTORYPATH" ]]; then
        # Führe die Datei aus (mit Fehlerbehandlung)
        if ! source "$SETFLAGREADINVENTORYPATH"; then
            echo "+++ e: Fehler: Fehler beim Ausführen von $SETFLAGREADINVENTORYPATH" >&2
            exit 1
        fi
    else
        echo "+++ e: Fehler: Keine Leseberechtigung für $SETFLAGREADINVENTORYPATH" >&2
        exit 1
    fi
else
    echo "+++ e: Fehler: Datei $SETFLAGREADINVENTORYPATH existiert nicht oder ist ein Symlink/Verzeichnis" >&2
    exit 1
fi



# Hilfetext
function f_json_auswertung_help {
cat <<EOF
Verwendung: $(basename "$0") [OPTIONEN]

Dieses Skript prüft die Aktualität verschiedener Docker-Images und des yt-dlp-Projekts.
Dazu werden Zeitstempel aus GitHub- und Docker-Hub-JSON-Daten ausgewertet.

Optionen:
  -j    JSON-Dateien herunterladen
        Lädt die benötigten JSON-Dateien erneut herunter:
          ytdlpalpine.json
          ytdlpdebian.json
          ytdlp.json
          ytdlp_ejs.json
          curl_cffi.json
          alpine.json
          python.json
          deno.json
          ffmpeg.json
        Ohne diese Option verwendet das Skript bereits vorhandene JSON-Dateien im aktuellen Verzeichnis.

  -i    Inventory Dateien der Repositories Docker_ytdlp_alpine und Docker_ytdlp_debian einlesen

  -v    Ausführliche Ausgabe aktivieren
        Gibt die mit yq aus den JSON-Dateien extrahierten Daten zusätzlich auf dem Bildschirm aus.

  -h    Diese Hilfe anzeigen

Beispiele:
  $(basename "$0") -i      Inventory-Dateien herunterladen und anschließend auswerten.
  $(basename "$0") -j      JSON-Dateien herunterladen und anschließend auswerten.
  $(basename "$0") -v      Vorhandene JSON-Dateien ausführlich auswerten.
  $(basename "$0") -jv     JSON-Dateien herunterladen und die extrahierten Daten anzeigen.
  $(basename "$0") -h      Diese Hilfe anzeigen.

Voraussetzungen:
- Bash
- curl
- yq (go-Version von mikefarah/yq)
- GNU date mit Unterstützung für die Option "-d"
- Internetzugang zum Abrufen der GitHub- und Docker-Hub-Daten

Hinweise:
  Ohne die Option -i oder -j müssen die benötigten Inventory- und JSON-Dateien bereits im  aktuellen Arbeitsverzeichnis vorhanden sein.
  Das Skript verwendet den Bash-Strict-Mode:    set -euo pipefail
  Dadurch wird die Ausführung beendet, sobald ein Fehler auftritt,  eine nicht gesetzte Variable verwendet wird oder ein Befehl in einer  Pipeline fehlschlägt.

Die Auswertung markiert Aktualisierungen, wenn:
 - ein Docker-Image neuer ist als der dazugehörige Stand des Projekts,
 - eine verwendete Komponente neuer ist als das zugehörige Docker-Projekt,
 - oder eine neuere yt-dlp-Version verfügbar ist.
EOF
}
# Funktion f_pfad_anlegen
function f_pfad_anlegen {
    local verzeichnisname=$1
     mkdir -p "$verzeichnisname"
     # Es wird noch eine Datei für mein KDI Desktop angelegt, die das Symbol violett anzeigt
     cat > "$verzeichnisname/.directory" <<EOF
[Desktop Entry]
Icon=folder-violet
EOF
}
#Ausgabe.json Dateien
function f_download_json_Dateien {
    if ! [ -d "$JSONAUSGABEVERZEICHNIS" ]; then
        f_pfad_anlegen "$JSONAUSGABEVERZEICHNIS"
    fi
    "${CURLBEFEHLARRAY[@]}" "$WIDUKINDALPINE_URL" -o "$JSONAUSGABEVERZEICHNIS$WIDUKINDALPINE_JSON"
    "${CURLBEFEHLARRAY[@]}" "$WIDUKINDDEBIAN_URL" -o "$JSONAUSGABEVERZEICHNIS$WIDUKINDDEBIAN_JSON"
    "${CURLBEFEHLARRAY[@]}" "$YTDLP_REPOSITORY_URL" -o "$JSONAUSGABEVERZEICHNIS$YTDLP_JSON"
    "${CURLBEFEHLARRAY[@]}" "$ALPINE_REPOSITORY_URL" -o "$JSONAUSGABEVERZEICHNIS$ALPINE_JSON"
    "${CURLBEFEHLARRAY[@]}" "$PYTHON_ON_DEBIAN_REPOSITORY_URL" -o "$JSONAUSGABEVERZEICHNIS$PYTHON_ON_DEBIAN_JSON"
    "${CURLBEFEHLARRAY[@]}" "$DENO_ON_DEBIAN_REPOSITORY_URL" -o "$JSONAUSGABEVERZEICHNIS$DENO_ON_DEBIAN_JSON"
    "${CURLBEFEHLARRAY[@]}" "$FFMPEG_ON_DEBIAN_REPOSITORY_URL" -o "$JSONAUSGABEVERZEICHNIS$FFMPEG_ON_DEBIAN_JSON"
    "${CURLBEFEHLARRAY[@]}" "$CURL_CFFI_REPOSITORY_URL" -o "$JSONAUSGABEVERZEICHNIS$CURL_CFFI_JSON"
    "${CURLBEFEHLARRAY[@]}" "$YTDLP_EJS_REPOSITORY_URL" -o "$JSONAUSGABEVERZEICHNIS$YTDLP_EJS_JSON"
}
function f_download_inventories_Dateien {
    if ! [ -d "$INVENTORIESAUSGABEVERZEICHNIS" ]; then
        f_pfad_anlegen "$INVENTORIESAUSGABEVERZEICHNIS"
    fi
    "${CURLBEFEHLARRAY[@]}" "$ALPINE_INVENTORY_URL" -o "$INVENTORIESAUSGABEVERZEICHNIS$ALPINE_INVENTORY_MD"
    "${CURLBEFEHLARRAY[@]}" "$DEBIAN_INVENTORY_URL" -o "$INVENTORIESAUSGABEVERZEICHNIS$DEBIAN_INVENTORY_MD"
}

function f_yq_test {
    local parameterstring=$1
    local jsondatei=$2
    yq -r "$parameterstring"  \
         "$jsondatei"

}

function f_inventory_ausgabe_on_screen {
    printf '\033[1m%s\033[0m\n' \
        "${FUNCNAME[0]} Ausgabe der Inventory-Dateien auf dem Bildschirm "

    printf "\nAlpine Package Inventory\n"
        cat "$INVENTORIESAUSGABEVERZEICHNIS$ALPINE_INVENTORY_MD"

    printf "\nDebian Package Inventory\n"
    cat "$INVENTORIESAUSGABEVERZEICHNIS$DEBIAN_INVENTORY_MD"

    printf '\033[1m%s\033[0m\n' \
        "${FUNCNAME[0]} ENDE"
}

function f_yq_ausgabe_on_screen {
    local -A json_parameter=(
        [$ALPINE_JSON]="$ALPINE_YQPARAMETERSTRING"
        [$PYTHON_ON_DEBIAN_JSON]="$PYTHON_YQPARAMETERSTRING"
        [$DENO_ON_DEBIAN_JSON]="$DENO_YQPARAMETERSTRING"
        [$FFMPEG_ON_DEBIAN_JSON]="$FFMPEG_YQPARAMETERSTRING"
        [$YTDLP_JSON]="$YTDLP_YQPARAMETERSTRING"
        [$YTDLP_EJS_JSON]="$YTDLP_EJS_YQPARAMETERSTRING"
        [$CURL_CFFI_JSON]="$CURL_CFFI_YQPARAMETERSTRING"
        [$WIDUKINDALPINE_JSON]="$WIDUKINDALPINE_YQPARAMETERSTRING"
        [$WIDUKINDDEBIAN_JSON]="$WIDUKINDDEBIAN_YQPARAMETERSTRING"
        )

    printf '\033[1m%s\033[0m\n' \
        "${FUNCNAME[0]} Ausgabe der json-Dateien auf dem Bildschirm "

    for json_datei in "${!json_parameter[@]}"; do
        printf '\nDatei: %s\n' "$json_datei"
        f_yq_test "${json_parameter[$json_datei]}" "$JSONAUSGABEVERZEICHNIS$json_datei"

    done

     printf '\033[1m%s\033[0m\n' \
        "${FUNCNAME[0]} ENDE"
}

function f_json_timestamps_einlesen {
    WIDUKINDALPINE_DATESTRING="$(f_yq_test "$WIDUKINDALPINE_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$WIDUKINDALPINE_JSON")"
    WIDUKINDALPINE_TIMESTAMP=$(date -u -d "$WIDUKINDALPINE_DATESTRING" +%s)
    WIDUKINDDEBIAN_DATESTRING="$(f_yq_test "$WIDUKINDDEBIAN_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$WIDUKINDDEBIAN_JSON")"
    WIDUKINDDEBIAN_TIMESTAMP="$(date -u -d "$WIDUKINDDEBIAN_DATESTRING" +%s)"
    YTDLP_DATESTRING="$(f_yq_test "$YTDLP_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$YTDLP_JSON")"
    YTDLP_TIMESTAMP="$(date -u -d "${YTDLP_DATESTRING//./-}" +%s)"
}

function f_json_version_und_timestamps_einlesen {
    IFS=$'\t' read -r YTDLP_EJS_VERSION YTDLP_EJS_DATESTRING < <(
       f_yq_test "$YTDLP_EJS_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$YTDLP_EJS_JSON"
    )
    YTDLP_EJS_TIMESTAMP="$(date -u -d "$YTDLP_EJS_DATESTRING" +%s)"
    IFS=$'\t' read -r CURL_CFFI_VERSION CURL_CFFI_DATESTRING < <(
       f_yq_test "$CURL_CFFI_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$CURL_CFFI_JSON"
    )
    CURL_CFFI_TIMESTAMP="$(date -u -d "$CURL_CFFI_DATESTRING" +%s)"

}
function f_timestamp_vergleichswerte_ausgeben {
   printf "\n%-32s Datum: %-29s : %d\n" \
    "Widukind42 Docker_ytdlp_alpine" \
    "$WIDUKINDALPINE_DATESTRING" \
    "$WIDUKINDALPINE_TIMESTAMP"

printf "%-32s Datum: %-29s : %d\n" \
    "Widukind42 Docker_ytdlp_debian" \
    "$WIDUKINDDEBIAN_DATESTRING" \
    "$WIDUKINDDEBIAN_TIMESTAMP"

printf "%-32s Datum: %-29s : %d\n" \
    "yt-dlp Projekt" \
    "$YTDLP_DATESTRING" \
    "$YTDLP_TIMESTAMP"

printf "%-32s Datum: %-29s : %d\n" \
    "yt-dlp-ejs Version $YTDLP_EJS_VERSION" \
    "$YTDLP_EJS_DATESTRING" \
    "$YTDLP_EJS_TIMESTAMP"

printf "%-32s Datum: %-29s : %d\n" \
    "curl_cffi Version $CURL_CFFI_VERSION" \
    "$CURL_CFFI_DATESTRING" \
    "$CURL_CFFI_TIMESTAMP"

printf "\n"

}

function f_print_date_status {
    local tag="$1"
    local date_string="$2"
    local reference_timestamp="$3"
    local timestamp
    local marker=""

    if [[ "$date_string" == "null" || -z "$date_string" ]]; then
        printf "%-20s %s\n" "$tag" "nicht vorhanden"
        return 0
    fi

    timestamp=$(date -u -d "$date_string" +%s )

    if (( timestamp > reference_timestamp )); then
        FLAG_ACTION_MERKER=true
        marker=" <-- nach Referenzdatum"
    fi

    printf "%-25s %s%s\n" "$tag" "$date_string" "$marker"
}

function f_verarbeiten_json_infos {
    printf "\n Alpine Images\n"
    f_yq_test "$ALPINE_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$ALPINE_JSON" |
        while IFS=$'\t' read -r name last_updated; do
            f_print_date_status \
             "$name" \
             "$last_updated" \
             "$WIDUKINDALPINE_TIMESTAMP"
         done

    printf "\n Python on Debian slim-trixie Images \n"
    f_yq_test "$PYTHON_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$PYTHON_ON_DEBIAN_JSON" |
        while IFS=$'\t' read -r name last_updated; do
            f_print_date_status \
             "$name" \
             "$last_updated" \
             "$WIDUKINDDEBIAN_TIMESTAMP"
         done

    printf "\n Deno on Debian Images\n"
    f_yq_test "$DENO_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$DENO_ON_DEBIAN_JSON" |
        while IFS=$'\t' read -r name last_updated; do
            f_print_date_status \
             "$name" \
             "$last_updated" \
             "$WIDUKINDDEBIAN_TIMESTAMP"
         done

    printf "\n ffmpeg/ffprobe on Debian Images\n"
    f_yq_test "$FFMPEG_YQPARAMETERSTRING" "$JSONAUSGABEVERZEICHNIS$FFMPEG_ON_DEBIAN_JSON" |
        while IFS=$'\t' read -r name last_updated; do
            f_print_date_status \
             "$name" \
             "$last_updated" \
             "$WIDUKINDDEBIAN_TIMESTAMP"
         done


}

function f_pruefen_widukind_aktualität {
    local Infostring=$1
    local infozeitstempel=$2
    #local ytdlpzeitstempel=$3
    if [ "$YTDLP_TIMESTAMP" -gt "$infozeitstempel" ]; then
       FLAG_ACTION_MERKER=true
       printf "\n Achtung! %s hat nicht die neueste yt-dlp Version\n" "$Infostring"
    fi
    if [ "$YTDLP_EJS_TIMESTAMP" -gt "$infozeitstempel" ]; then
       FLAG_ACTION_MERKER=true
       printf "\n Achtung! %s hat nicht die neueste yt-dlp-ejs Version\n" "$Infostring"
    fi
    if [ "$CURL_CFFI_TIMESTAMP" -gt "$infozeitstempel" ]; then
       FLAG_ACTION_MERKER=true
       printf "\n Achtung! %s hat nicht die neueste curl_cffi Version\n" "$Infostring"
    fi


}

function f_json_auswertung_Hauptschleife {

    #Parameter auswerten

	while getopts "ijvh" option; do
		case $option in
		#bei Werten: wert="$OPTARG";;
		i) FLAG_INVENTORIES_EINLESEN=true ;;
		j) FLAG_JSON_EINLESEN=true ;;
		v) FLAG_VERBOSE=true ;;
		h) f_json_auswertung_help
			exit
			;;
		*)
			echo "+++ e: UNBEKANNER OPTIONSPARAMETER $option"
			f_json_auswertung_help
			exit
			;;
		esac
	done

	shift "$((OPTIND - 1))"

    if $FLAG_JSON_EINLESEN; then
        f_download_json_Dateien
    fi
    if $FLAG_INVENTORIES_EINLESEN; then
        f_download_inventories_Dateien
    fi
    if $FLAG_VERBOSE; then
        f_yq_ausgabe_on_screen
        f_inventory_ausgabe_on_screen
    fi
    f_read_inventory "$INVENTORIESAUSGABEVERZEICHNIS$ALPINE_INVENTORY_MD" "ALPINEINV_"
    f_read_inventory "$INVENTORIESAUSGABEVERZEICHNIS$DEBIAN_INVENTORY_MD" "DEBIANINV_"
    f_json_timestamps_einlesen
    f_json_version_und_timestamps_einlesen
    f_timestamp_vergleichswerte_ausgeben
    f_inventory_variablen_ausgeben
    f_verarbeiten_json_infos
    f_pruefen_widukind_aktualität "Docker_ytdlp_alpine" "$WIDUKINDALPINE_TIMESTAMP"
    f_pruefen_widukind_aktualität "Docker_ytdlp_debian" "$WIDUKINDDEBIAN_TIMESTAMP"
    #f_pruefen_widukind_aktualität "TESTDocker_ytdlp_alpine" "$WIDUKINDALPINE_TIMESTAMP" 1787761639
    if $FLAG_ACTION_MERKER; then
       printf "\n +++++++++++++++++ UPDATE INFO BEACHTEN +++++++++++++++++++++++++++++++++\n"
    fi

}

f_json_auswertung_Hauptschleife "$@"

```
## read_inventory.sh

```
#!/usr/bin/env bash

function f_read_inventory() {
 # folgende Variablen werden angelegt:
 # prefix_CURL_CFFI_VERSION=0.16.3
 # prefix_DENO_INFO='2.9.5 (stable, release, x86_64-unknown-linux-gnu)'
 # prefix_DENO_VERSION=2.9.5
 # prefix_FFMPEG_INFO='9.0.1 Copyright (c) 2000-2026 the FFmpeg developers'
 # prefix_FFMPEG_VERSION=9.0.1
 # prefix_FFPROBE_INFO='9.0.1 Copyright (c) 2007-2026 the FFmpeg developers'
 # prefix_FFPROBE_VERSION=9.0.1
 # prefix_INVENTORY_DATE='2026-09-02 14:39:08 UTC'
 # prefix_PYTHON_VERSION=3.14.7
 # prefix_YTDLP_EJS_VERSION=0.8.0
 # prefix_YTDLP_VERSION=2026.08.19
 # prefix_VERSION=13

    local inventory_file="${1:?Datei fehlt}"
    local prefix="${2:-}"

    if [[ ! -f "$inventory_file" ]]; then
        printf 'Datei nicht gefunden: %s\n' "$inventory_file" >&2
        return 1
    fi

    # Nur gültige Shell-Variablennamen als Prefix akzeptieren
    if [[ -n "$prefix" && ! "$prefix" =~ ^[a-zA-Z_][a-zA-Z0-9_]*_$ ]]; then
        printf 'Ungültiges Prefix: %s\n' "$prefix" >&2
        printf 'Das Prefix muss beispielsweise "DEBIAN13_" lauten.\n' >&2
        return 1
    fi

    local value

    value=$(
        sed -nE 's/^### Package Inventory \(Stand: (.*)\)$/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}INVENTORY_DATE" '%s' "$value"

    value=$(
        sed -nE 's/^- Alpine Linux v(.*)$/\1/p' \
            "$inventory_file"
    )
    if [[ -z "$value" ]]; then
    #Debian GNU/Linux 13 (trixie)
       value=$(
        sed -nE 's/^- Debian GNU\/Linux ([0-9]+) \(.*\)$/\1/p'  \
            "$inventory_file"
       )
    fi
    printf -v "${prefix}VERSION" '%s' "$value"

    value=$(
        sed -nE 's/^- (.*Linux.*$)/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}LINUXSTRING" '%s' "$value"

    value=$(
        sed -nE 's/^- Python (.*)$/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}PYTHON_VERSION" '%s' "$value"

    value=$(
        sed -nE 's/^  - yt-dlp-ejs version (.*)$/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}YTDLP_EJS_VERSION" '%s' "$value"

    value=$(
        sed -nE 's/^  - curl_cffi version (.*)$/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}CURL_CFFI_VERSION" '%s' "$value"

    value=$(
        sed -nE 's/^- yt-dlp version (.*)$/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}YTDLP_VERSION" '%s' "$value"

    value=$(
        sed -nE 's/^- ffmpeg version (.*)$/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}FFMPEG_INFO" '%s' "$value"
    printf -v "${prefix}FFMPEG_VERSION" '%s' "${value%% *}"

    value=$(
        sed -nE 's/^- ffprobe version (.*)$/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}FFPROBE_INFO" '%s' "$value"
    printf -v "${prefix}FFPROBE_VERSION" '%s' "${value%% *}"

    value=$(
        sed -nE 's/^- deno (.*)$/\1/p' \
            "$inventory_file"
    )
    printf -v "${prefix}DENO_INFO" '%s' "$value"
    printf -v "${prefix}DENO_VERSION" '%s' "${value%% *}"
}


function f_inventory_variablen_ausgeben {
    # prefix_CURL_CFFI_VERSION=0.16.3
    # prefix_DENO_INFO='2.9.5 (stable, release, x86_64-unknown-linux-gnu)'
    # prefix_DENO_VERSION=2.9.5
    # prefix_FFMPEG_INFO='9.0.1 Copyright (c) 2000-2026 the FFmpeg developers'
    # prefix_FFMPEG_VERSION=9.0.1
    # prefix_FFPROBE_INFO='9.0.1 Copyright (c) 2007-2026 the FFmpeg developers'
    # prefix_FFPROBE_VERSION=9.0.1
    # prefix_INVENTORY_DATE='2026-09-02 14:39:08 UTC'
    # prefix_PYTHON_VERSION=3.14.7
    # prefix_YTDLP_EJS_VERSION=0.8.0
    # prefix_YTDLP_VERSION=2026.08.19
    # prefix_VERSION=13
    printf "%-15s\t%-20s\t%-15s\n" "Komponente" "Alpine-Image"    "Python on Debian Image"
    printf "%-15s\t%-20s\t%-15s\n" "Linux Basis" "$ALPINEINV_LINUXSTRING" "$DEBIANINV_LINUXSTRING"
    printf "%-15s\t%-20s\t%-15s\n" "Linux Version" "$ALPINEINV_VERSION" "$DEBIANINV_VERSION"
    printf "%-15s\t%-20s\t%-15s\n" "Python" "$ALPINEINV_PYTHON_VERSION" "$DEBIANINV_PYTHON_VERSION"
    printf "%-15s\t%-20s\t%-15s\n" "yt-dlp" "$ALPINEINV_YTDLP_VERSION" "$DEBIANINV_YTDLP_VERSION"
    printf "%-15s\t%-20s\t%-15s\n" " yt-dlp-ejs" "$ALPINEINV_YTDLP_EJS_VERSION" "$DEBIANINV_YTDLP_EJS_VERSION"
    printf "%-15s\t%-20s\t%-15s\n" " curl_cffi" "$ALPINEINV_CURL_CFFI_VERSION" "$DEBIANINV_CURL_CFFI_VERSION"
    printf "%-15s\t%-20s\t%-15s\n" "Deno" "$ALPINEINV_DENO_VERSION" "$DEBIANINV_DENO_VERSION"
    printf "%-15s\t%-20s\t%-15s\n" "ffmpeg" "$ALPINEINV_FFMPEG_VERSION" "$DEBIANINV_FFMPEG_VERSION"
    printf "%-15s\t%-20s\t%-15s\n\n" "ffprobe" "$ALPINEINV_FFPROBE_VERSION" "$DEBIANINV_FFPROBE_VERSION"


}

# Ausführung der Hauptschleife, wenn dieses Script unmittelbar von einem Terminal aufgerufen wurde
if [[ ${BASH_SOURCE[0]} == "$0" ]]; then
    INVENTORIESAUSGABEVERZEICHNIS="./Inventories/"
    DEBIAN_INVENTORY_MD="DebianPackageInventory.md"
    ALPINE_INVENTORY_MD="AlpinePackageInventory.md"

    f_read_inventory "$INVENTORIESAUSGABEVERZEICHNIS$ALPINE_INVENTORY_MD" "ALPINEINV_"
    f_read_inventory "$INVENTORIESAUSGABEVERZEICHNIS$DEBIAN_INVENTORY_MD" "DEBIANINV_"

    f_inventory_variablen_ausgeben

else
	echo "+++ i: SHLVL         = $SHLVL"
	echo "+++ i: \$0           = $0"
	echo "+++ i: basename name = $(basename "$0")"
	echo "+++ i: Scriptname    = ${0##*/}"
	echo "+++ i: BASH_SCRIPT   = ${BASH_SOURCE[*]}"
fi

```

