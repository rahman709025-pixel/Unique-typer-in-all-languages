require "import"
import "android.content.Intent"
import "android.speech.SpeechRecognizer"
import "android.speech.RecognitionListener"
import "android.speech.RecognizerIntent"
import "android.app.AlertDialog"
import "android.view.WindowManager"
import "android.widget.EditText"
import "android.widget.LinearLayout"
import "android.widget.ListView"
import "android.widget.ArrayAdapter"
import "android.text.TextWatcher"
import "android.content.Context"

local editText = service.getEditText()
local prefs = service.getSharedPreferences("UniqueTyperPrefs", Context.MODE_PRIVATE)

local languages = {
  {"Afrikaans (South Africa)", "af-ZA"}, {"Azerbaijani (Azerbaijan)", "az-AZ"}, {"Indonesian (Indonesia)", "id-ID"},
  {"Malay (Malaysia)", "ms-MY"}, {"Javanese (Indonesia)", "jv-ID"}, {"Sundanese (Indonesia)", "su-ID"},
  {"Catalan (Spain)", "ca-ES"}, {"Czech (Czech Republic)", "cs-CZ"}, {"Danish (Denmark)", "da-DK"},
  {"German (Germany)", "de-DE"}, {"Estonian (Estonia)", "et-EE"}, {"English (Generic)", "en"},
  {"English (India)", "en-IN"}, {"English (UK)", "en-GB"}, {"English (US)", "en-US"}, 
  {"Spanish (Spain)", "es-ES"}, {"Spanish (Mexico)", "es-MX"}, {"French (France)", "fr-FR"}, 
  {"Italian (Italy)", "it-IT"}, {"Portuguese (Portugal)", "pt-PT"}, {"Russian (Russia)", "ru-RU"}, 
  {"Turkish (Turkey)", "tr-TR"}, {"Arabic (Saudi Arabia)", "ar-SA"}, {"Arabic (Egypt)", "ar-EG"}, 
  {"Persian (Iran)", "fa-IR"}, {"Urdu (Pakistan)", "ur-PK"}, {"Urdu (India)", "ur-IN"}, 
  {"Hindi (India)", "hi-IN"}, {"Punjabi (India)", "pa-IN"}, {"Bengali (Bangladesh)", "bn-BD"}, 
  {"Mandarin Chinese (Mainland China)", "zh-CN"}, {"Japanese (Japan)", "ja-JP"}
}

local selectedLangCode = prefs.getString("lang_code", "ur-PK")
local selectedLangName = prefs.getString("lang_name", "Urdu (Pakistan)")

function showLanguagePicker()
  local layout = LinearLayout(service)
  layout.setOrientation(LinearLayout.VERTICAL)
  layout.setPadding(40, 20, 40, 20)

  local searchBox = EditText(service)
  searchBox.setHint("Search Language...")
  layout.addView(searchBox)

  local listView = ListView(service)
  layout.addView(listView)

  local adapter = ArrayAdapter(service, android.R.layout.simple_list_item_1)
  for i, v in ipairs(languages) do adapter.add(v[1]) end
  listView.setAdapter(adapter)

  local pickerDialog = AlertDialog.Builder(service)
    .setTitle("Select Language")
    .setView(layout)
    .setNegativeButton("Close", nil)
    .create()

  searchBox.addTextChangedListener(TextWatcher{
    onTextChanged = function(s, start, before, count)
      adapter.getFilter().filter(tostring(s))
    end
  })

  listView.setOnItemClickListener(function(parent, view, position, id)
    local selectedName = tostring(view.getText())
    for i, v in ipairs(languages) do
      if v[1] == selectedName then
        selectedLangCode = v[2]
        selectedLangName = v[1]
        
        local edit = prefs.edit()
        edit.putString("lang_code", selectedLangCode)
        edit.putString("lang_name", selectedLangName)
        edit.commit()
        
        service.speak("Selected: " .. v[1])
        pickerDialog.dismiss()
        break
      end
    end
  end)

  pickerDialog.getWindow().setType(WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY)
  pickerDialog.show()
end

function showCustomDialog()
  local items = {"Select Language ("..selectedLangName..")", "About Unique Typer", "Exit"}
  local builder = AlertDialog.Builder(service)
    .setTitle("Unique Typer Menu")
    .setItems(items, function(dialog, which)
      if which == 0 then
        showLanguagePicker()
      elseif which == 1 then
        local aboutDialog = AlertDialog.Builder(service)
          .setTitle("About Unique Typer")
          .setMessage("Unique Typer v2.0\n\n• Settings Saved Automatically.")
          .setPositiveButton("OK", nil)
          .create()
        aboutDialog.getWindow().setType(WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY)
        aboutDialog.show()
      end
    end)

  local mainDialog = builder.create()
  mainDialog.getWindow().setType(WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY)
  mainDialog.show()
end

if not editText then
  showCustomDialog()
  return
end

local context = service.getApplicationContext()
local speechRec = SpeechRecognizer.createSpeechRecognizer(context)

local listener = RecognitionListener {
  onResults = function(results)
    local resultsArray = results.getParcelableArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
    if resultsArray and resultsArray.size() > 0 then
      local spokenText = resultsArray.get(0)
      if not spokenText:match("[.?!۔]$") then
        spokenText = spokenText .. (selectedLangCode:find("ur") and "۔" or ".")
      end
      service.insertText(editText, spokenText)
    end
    speechRec.destroy()
  end,
  onError = function() speechRec.destroy() end
}

local intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH)
intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE, selectedLangCode)
intent.putExtra("android.speech.extra.EXTRA_ADDITIONAL_LANGUAGES", {selectedLangCode})

speechRec.setRecognitionListener(listener)
speechRec.startListening(intent)