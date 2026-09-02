Last updated: September 2, 2026

# Motivation
The Dockerfile stored in the Widukind42/Docker_ytdlp_alpine repository uses various ‘ingredients’ from other projects. It is therefore necessary to monitor the individual ingredients in order to determine whether it would be advisable to rebuild the image generated from the Dockerfile. Since I haven't found an easy way to automatically generate this information from the repository—for example, using a workflow—I decided to collect and analyze this information using a local Bash script. In the process, I discovered that GitHub and Docker Hub provide some information in the form of JSON files. Querying these JSON files seems to me to be the easiest way. I hope I've identified the right information for my needs. Hopefully, I'll figure that out over time. I'm downloading the files to my computer first so I can "play around" with the information without having to retrieve the same data every time.

# My Bash Script

```
#!/bin/bash
#Strict Mode
#Quelle: http://redsymbol.net/articles/unofficial-bash-strict-mode/
set -euo pipefail
IFS=$'\n\t'

#Parameter Flags
FLAG_JSON_EINLESEN=false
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

#JSON-Ausgabedateien
AUSGABEVERZEICHNIS="./json_Dateien/"
WIDUKINDALPINE_JSON="ytdlpalpine.json"
WIDUKINDDEBIAN_JSON="ytdldebian.json"
YTDLP_JSON="ytdl.json"
ALPINE_JSON="alpine.json"
PYTHON_ON_DEBIAN_JSON="python.json"
DENO_ON_DEBIAN_JSON="deno.json"
FFMPEG_ON_DEBIAN_JSON="ffmpeg.json"
CURL_CFFI_JSON="curl_cffi.json"
YTDLP_EJS_JSON="ytdlp_ejs.json"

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
#curl_cffi  Projekt
CURL_CFFI_YQPARAMETERSTRING=' [.info.version, (.releases[.info.version][0] | .upload_time_iso_8601)]
                            | @tsv
                            '
YTDLP_EJS_YQPARAMETERSTRING=' [.info.version, (.releases[.info.version][0] | .upload_time_iso_8601)]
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
PYTHON_YQPARAMETERSTRING=' .results[]
                         | select(.name
                         | contains("slim-trixie"))
                         | [.name, .last_updated]
                         | @tsv
                         '
# Das aktuelle Deno
DENO_YQPARAMETERSTRING=' .results[]
                       | select(.name
                       | contains("bin"))
                       | [.name, .last_updated]
                       | @tsv
                       '
# Zu ffmpeg
FFMPEG_YQPARAMETERSTRING=' .results[]
                         | select(.name | test("^9$|^9\.[0-9].*$"))
                         | [.name, .last_updated]
                         | @tsv
                         '

FLAG_ACTIOPN_MERKER=false
# Hilfetext
function f_json_auswertung_help {
cat <<EOF
Verwendung: $(basename "$0") [OPTIONEN]

Dieses Skript prüft die Aktualität verschiedener Docker-Images und des yt-dlp-Projekts.
Dazu werden Zeitstempel aus GitHub- und Docker-Hub-JSON-Daten ausgewertet.

Optionen:
  -z    JSON-Dateien herunterladen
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

  -v    Ausführliche Ausgabe aktivieren
        Gibt die mit yq aus den JSON-Dateien extrahierten Daten zusätzlich auf dem Bildschirm aus.

  -h    Diese Hilfe anzeigen

Beispiele:
  $(basename "$0") -z      JSON-Dateien herunterladen und anschließend auswerten.
  $(basename "$0") -v      Vorhandene JSON-Dateien ausführlich auswerten.
  $(basename "$0") -zv     JSON-Dateien herunterladen und die extrahierten Daten anzeigen.
  $(basename "$0") -h      Diese Hilfe anzeigen.

Voraussetzungen:
- Bash
- curl
- yq
- GNU date mit Unterstützung für die Option "-d"
- Internetzugang zum Abrufen der GitHub- und Docker-Hub-Daten

Hinweise:
  Ohne die Option -z müssen die benötigten JSON-Dateien bereits im  aktuellen Arbeitsverzeichnis vorhanden sein.
  Das Skript verwendet den Bash-Strict-Mode:    set -euo pipefail
  Dadurch wird die Ausführung beendet, sobald ein Fehler auftritt,  eine nicht gesetzte Variable verwendet wird oder ein Befehl in einer  Pipeline fehlschlägt.

Die Auswertung markiert Aktualisierungen, wenn:
 - ein Docker-Image neuer ist als der dazugehörige Stand des Projekts,
 - eine verwendete Komponente neuer ist als das zugehörige Docker-Projekt,
 - oder eine neuere yt-dlp-Version verfügbar ist.
EOF
}

#Ausgabe.json Dateien
function f_download_json_Dateien {
    "${CURLBEFEHLARRAY[@]}" "$WIDUKINDALPINE_URL" -o "$AUSGABEVERZEICHNIS$WIDUKINDALPINE_JSON"
    "${CURLBEFEHLARRAY[@]}" "$WIDUKINDDEBIAN_URL" -o "$AUSGABEVERZEICHNIS$WIDUKINDDEBIAN_JSON"
    "${CURLBEFEHLARRAY[@]}" "$YTDLP_REPOSITORY_URL" -o "$AUSGABEVERZEICHNIS$YTDLP_JSON"
    "${CURLBEFEHLARRAY[@]}" "$ALPINE_REPOSITORY_URL" -o "$AUSGABEVERZEICHNIS$ALPINE_JSON"
    "${CURLBEFEHLARRAY[@]}" "$PYTHON_ON_DEBIAN_REPOSITORY_URL" -o "$AUSGABEVERZEICHNIS$PYTHON_ON_DEBIAN_JSON"
    "${CURLBEFEHLARRAY[@]}" "$DENO_ON_DEBIAN_REPOSITORY_URL" -o "$AUSGABEVERZEICHNIS$DENO_ON_DEBIAN_JSON"
    "${CURLBEFEHLARRAY[@]}" "$FFMPEG_ON_DEBIAN_REPOSITORY_URL" -o "$AUSGABEVERZEICHNIS$FFMPEG_ON_DEBIAN_JSON"
    "${CURLBEFEHLARRAY[@]}" "$CURL_CFFI_REPOSITORY_URL" -o "$AUSGABEVERZEICHNIS$CURL_CFFI_JSON"
    "${CURLBEFEHLARRAY[@]}" "$YTDLP_EJS_REPOSITORY_URL" -o "$AUSGABEVERZEICHNIS$YTDLP_EJS_JSON"
}

function f_yq_test {
    local parameterstring=$1
    local jsondatei=$2
    yq -r "$parameterstring"  \
         "$jsondatei"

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
        f_yq_test "${json_parameter[$json_datei]}" "$AUSGABEVERZEICHNIS$json_datei"

    done

     printf '\033[1m%s\033[0m\n' \
        "${FUNCNAME[0]} ENDE"
}

function f_json_timestamps_einlesen {
    WIDUKINDALPINE_DATESTRING="$(f_yq_test "$WIDUKINDALPINE_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$WIDUKINDALPINE_JSON")"
    WIDUKINDALPINE_TIMESTAMP=$(date -u -d "$WIDUKINDALPINE_DATESTRING" +%s)
    WIDUKINDDEBIAN_DATESTRING="$(f_yq_test "$WIDUKINDDEBIAN_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$WIDUKINDDEBIAN_JSON")"
    WIDUKINDDEBIAN_TIMESTAMP="$(date -u -d "$WIDUKINDDEBIAN_DATESTRING" +%s)"
    YTDLP_DATESTRING="$(f_yq_test "$YTDLP_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$YTDLP_JSON")"
    YTDLP_TIMESTAMP="$(date -u -d "${YTDLP_DATESTRING//./-}" +%s)"
}

function f_json_version_und_timestamps_einlesen {
    IFS=$'\t' read -r YTDLP_EJS_VERSION YTDLP_EJS_DATESTRING < <(
       f_yq_test "$YTDLP_EJS_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$YTDLP_EJS_JSON"
    )
    YTDLP_EJS_TIMESTAMP="$(date -u -d "$YTDLP_EJS_DATESTRING" +%s)"
    IFS=$'\t' read -r CURL_CFFI_VERSION CURL_CFFI_DATESTRING < <(
       f_yq_test "$CURL_CFFI_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$CURL_CFFI_JSON"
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
        FLAG_ACTIOPN_MERKER=true
        marker=" <-- nach Referenzdatum"
    fi

    printf "%-20s %s%s\n" "$tag" "$date_string" "$marker"
}

function f_verarbeiten_json_infos {
    printf "\n Alpine Images\n"
    f_yq_test "$ALPINE_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$ALPINE_JSON" |
        while IFS=$'\t' read -r name last_updated; do
            f_print_date_status \
             "$name" \
             "$last_updated" \
             "$WIDUKINDALPINE_TIMESTAMP"
         done

    printf "\n Python on Debian slim-trixie Images \n"
    f_yq_test "$PYTHON_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$PYTHON_ON_DEBIAN_JSON" |
        while IFS=$'\t' read -r name last_updated; do
            f_print_date_status \
             "$name" \
             "$last_updated" \
             "$WIDUKINDDEBIAN_TIMESTAMP"
         done

    printf "\n Deno on Debian Images\n"
    f_yq_test "$DENO_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$DENO_ON_DEBIAN_JSON" |
        while IFS=$'\t' read -r name last_updated; do
            f_print_date_status \
             "$name" \
             "$last_updated" \
             "$WIDUKINDDEBIAN_TIMESTAMP"
         done

    printf "\n ffmpeg/ffprobe on Debian Images\n"
    f_yq_test "$FFMPEG_YQPARAMETERSTRING" "$AUSGABEVERZEICHNIS$FFMPEG_ON_DEBIAN_JSON" |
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
       FLAG_ACTIOPN_MERKER=true
       printf "\n Achtung! %s hat nicht die neueste yt-dlp Version\n" "$Infostring"
    fi
    if [ "$YTDLP_EJS_TIMESTAMP" -gt "$infozeitstempel" ]; then
       FLAG_ACTIOPN_MERKER=true
       printf "\n Achtung! %s hat nicht die neueste yt-dlp-ejs Version\n" "$Infostring"
    fi
    if [ "$CURL_CFFI_TIMESTAMP" -gt "$infozeitstempel" ]; then
       FLAG_ACTIOPN_MERKER=true
       printf "\n Achtung! %s hat nicht die neueste curl_cffi Version\n" "$Infostring"
    fi


}

function f_json_auswertung_Hauptschleife {

    #Parameter auswerten

	while getopts "zvh" option; do
		case $option in
		#bei Werten: wert="$OPTARG";;
		z) FLAG_JSON_EINLESEN=true ;;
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
    if $FLAG_VERBOSE; then
        f_yq_ausgabe_on_screen
    fi
    f_json_timestamps_einlesen
    f_json_version_und_timestamps_einlesen
    f_timestamp_vergleichswerte_ausgeben
    f_verarbeiten_json_infos
    f_pruefen_widukind_aktualität "Docker_ytdlp_alpine" "$WIDUKINDALPINE_TIMESTAMP"
    f_pruefen_widukind_aktualität "Docker_ytdlp_debian" "$WIDUKINDDEBIAN_TIMESTAMP"
    #f_pruefen_widukind_aktualität "TESTDocker_ytdlp_alpine" "$WIDUKINDALPINE_TIMESTAMP" 1787761639
    if $FLAG_ACTIOPN_MERKER; then
       printf "\n +++++++++++++++++ UPDATE INFO BEACHTEN +++++++++++++++++++++++++++++++++\n"
    fi

}

f_json_auswertung_Hauptschleife "$@"


```
I call it `json_auswerten.sh`