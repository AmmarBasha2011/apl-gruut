Last updated: 2026-12-11

# مكتبة gruut للغة APL

مكتبة gruut للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `gruut`.

## التثبيت

```
عمار مكتبة تحميل gruut
```

أو من داخل مشروعك:

```apl
استورد gruut
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `gruut`، فلازم تكون متسطبة:

```
pip install gruut
```

## الكلمات اللي بتضيفها

**260 عنصراً عربياً** (الدوال: 221، الثوابت: 39).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جروت_بوس_ترين_موديل` | `gruut.pos.train_model` | دالة |
| `جروت_بوس_جزء_من_سبيتش_تاجير` | `gruut.pos.PartOfSpeechTagger` | دالة |
| `جروت_بوس_جزء_من_سبيتش_تاجير_ديكود_نص` | `gruut.pos.PartOfSpeechTagger.decode_string` | دالة |
| `جروت_بوس_جزء_من_سبيتش_تاجير_سينت_2_فيتوريس` | `gruut.pos.PartOfSpeechTagger.sent2features` | دالة |
| `جروت_بوس_جزء_من_سبيتش_تاجير_كلمة_2_فيتوريس` | `gruut.pos.PartOfSpeechTagger.word2features` | دالة |
| `جروت_بوس_جزء_من_سبيتش_تاجير_لوكال_فيتوريس` | `gruut.pos.PartOfSpeechTagger.local_features` | دالة |
| `جروت_بوس_جزء_من_سبيتش_تاجير_ينكود_نص` | `gruut.pos.PartOfSpeechTagger.encode_string` | دالة |
| `جروت_بوس_دو_بريديكت` | `gruut.pos.do_predict` | دالة |
| `جروت_بوس_دو_برينت_لابيلس` | `gruut.pos.do_print_labels` | دالة |
| `جروت_بوس_دو_ترين` | `gruut.pos.do_train` | دالة |
| `جروت_بوس_دو_تيست` | `gruut.pos.do_test` | دالة |
| `جروت_بوس_مين` | `gruut.pos.main` | دالة |
| `جروت_ج_2_ب_ترين` | `gruut.g2p.train` | دالة |
| `جروت_ج_2_ب_جرافيميس_إلى_فونيميس` | `gruut.g2p.GraphemesToPhonemes` | دالة |
| `جروت_ج_2_ب_جرافيميس_إلى_فونيميس_جرافيم_2_فيتوريس` | `gruut.g2p.GraphemesToPhonemes.grapheme2features` | دالة |
| `جروت_ج_2_ب_جرافيميس_إلى_فونيميس_ديكود_نص` | `gruut.g2p.GraphemesToPhonemes.decode_string` | دالة |
| `جروت_ج_2_ب_جرافيميس_إلى_فونيميس_كلمة_2_فيتوريس` | `gruut.g2p.GraphemesToPhonemes.word2features` | دالة |
| `جروت_ج_2_ب_جرافيميس_إلى_فونيميس_ينكود_نص` | `gruut.g2p.GraphemesToPhonemes.encode_string` | دالة |
| `جروت_ج_2_ب_دو_بريديكت` | `gruut.g2p.do_predict` | دالة |
| `جروت_ج_2_ب_دو_ترين` | `gruut.g2p.do_train` | دالة |
| `جروت_ج_2_ب_دو_تيست` | `gruut.g2p.do_test` | دالة |
| `جروت_ج_2_ب_فونيتيساوروس_دو_بريديكت` | `gruut.g2p_phonetisaurus.do_predict` | دالة |
| `جروت_ج_2_ب_فونيتيساوروس_دو_تيست` | `gruut.g2p_phonetisaurus.do_test` | دالة |
| `جروت_ج_2_ب_فونيتيساوروس_فونيتيساوروس_جراف` | `gruut.g2p_phonetisaurus.PhonetisaurusGraph` | دالة |
| `جروت_ج_2_ب_فونيتيساوروس_فونيتيساوروس_جراف_ج_2_ب` | `gruut.g2p_phonetisaurus.PhonetisaurusGraph.g2p` | دالة |
| `جروت_ج_2_ب_فونيتيساوروس_فونيتيساوروس_جراف_ج_2_ب_واحد` | `gruut.g2p_phonetisaurus.PhonetisaurusGraph.g2p_one` | دالة |
| `جروت_ج_2_ب_فونيتيساوروس_فونيتيساوروس_جراف_حمّل` | `gruut.g2p_phonetisaurus.PhonetisaurusGraph.load` | دالة |
| `جروت_ج_2_ب_فونيتيساوروس_مين` | `gruut.g2p_phonetisaurus.main` | دالة |
| `جروت_ج_2_ب_مين` | `gruut.g2p.main` | دالة |
| `جروت_جلب_سوبورتيد_لانجواجيس` | `gruut.get_supported_languages` | دالة |
| `جروت_سينتينسيس` | `gruut.sentences` | دالة |
| `جروت_فونيميز_سقليت_فونيميزير` | `gruut.phonemize.SqlitePhonemizer` | دالة |
| `جروت_كوربوس_2_دب_مين` | `gruut.corpus2db.main` | دالة |
| `جروت_كونست_SSML_بارسينج_حالة` | `gruut.const.SSMLParsingState` | دالة |
| `جروت_كونست_افتراضي_جلب_وهيتيسباك` | `gruut.const.default_get_whitespace` | دالة |
| `جروت_كونست_افتراضي_قسّم_كلمات` | `gruut.const.default_split_words` | دالة |
| `جروت_كونست_افتراضي_نورماليز_وهيتيسباك` | `gruut.const.default_normalize_whitespace` | دالة |
| `جروت_كونست_باراجراف_نود` | `gruut.const.ParagraphNode` | دالة |
| `جروت_كونست_بريك_كلمة_نود` | `gruut.const.BreakWordNode` | دالة |
| `جروت_كونست_بريك_نود` | `gruut.const.BreakNode` | دالة |
| `جروت_كونست_بريك_نود_جلب_ميليسيكوندس` | `gruut.const.BreakNode.get_milliseconds` | دالة |
| `جروت_كونست_بريك_نوع` | `gruut.const.BreakType` | دالة |
| `جروت_كونست_بوست_بروسيس_سينتينك` | `gruut.const.PostProcessSentence` | دالة |
| `جروت_كونست_بونكتواتيون_كلمة_نود` | `gruut.const.PunctuationWordNode` | دالة |
| `جروت_كونست_جراف_نوع` | `gruut.const.GraphType` | دالة |
| `جروت_كونست_جراف_نوع_أضف_نود` | `gruut.const.GraphType.add_node` | دالة |
| `جروت_كونست_جراف_نوع_أضف_يدج` | `gruut.const.GraphType.add_edge` | دالة |
| `جروت_كونست_جراف_نوع_أضف_يدجيس_فروم` | `gruut.const.GraphType.add_edges_from` | دالة |
| `جروت_كونست_جراف_نوع_احذف_يدجيس_فروم` | `gruut.const.GraphType.remove_edges_from` | دالة |
| `جروت_كونست_جراف_نوع_اوت_ديجري` | `gruut.const.GraphType.out_degree` | دالة |
| `جروت_كونست_جراف_نوع_اوت_يدجيس` | `gruut.const.GraphType.out_edges` | دالة |
| `جروت_كونست_جراف_نوع_بريديسيسورس` | `gruut.const.GraphType.predecessors` | دالة |
| `جروت_كونست_جراف_نوع_سوكسيسورس` | `gruut.const.GraphType.successors` | دالة |
| `جروت_كونست_جلب_أجزاء_من_سبيتش` | `gruut.const.GetPartsOfSpeech` | دالة |
| `جروت_كونست_جويس_فونيميس` | `gruut.const.GuessPhonemes` | دالة |
| `جروت_كونست_سبيك_نود` | `gruut.const.SpeakNode` | دالة |
| `جروت_كونست_سينتينك` | `gruut.const.Sentence` | دالة |
| `جروت_كونست_سينتينك_نود` | `gruut.const.SentenceNode` | دالة |
| `جروت_كونست_كلمة` | `gruut.const.Word` | دالة |
| `جروت_كونست_كلمة_رول` | `gruut.const.WordRole` | دالة |
| `جروت_كونست_كلمة_نود` | `gruut.const.WordNode` | دالة |
| `جروت_كونست_لوكوب_فونيميس` | `gruut.const.LookupPhonemes` | دالة |
| `جروت_كونست_ليكسيم` | `gruut.const.Lexeme` | دالة |
| `جروت_كونست_مارك_نود` | `gruut.const.MarkNode` | دالة |
| `جروت_كونست_ميب_كومبيل_ريجيكس` | `gruut.const.maybe_compile_regex` | دالة |
| `جروت_كونست_نص_بروسيسور_سيتينجس` | `gruut.const.TextProcessorSettings` | دالة |
| `جروت_كونست_نص_بروسيسور_سيتينجس_جلب_وهيتيسباك` | `gruut.const.TextProcessorSettings.get_whitespace` | دالة |
| `جروت_كونست_نص_بروسيسور_سيتينجس_قسّم_كلمات` | `gruut.const.TextProcessorSettings.split_words` | دالة |
| `جروت_كونست_نص_بروسيسور_سيتينجس_نورماليز_وهيتيسباك` | `gruut.const.TextProcessorSettings.normalize_whitespace` | دالة |
| `جروت_كونست_نص_بروسيسور_سيتينجس_هل_ميب_تاريخ` | `gruut.const.TextProcessorSettings.is_maybe_date` | دالة |
| `جروت_كونست_نص_بروسيسور_سيتينجس_هل_ميب_رقم` | `gruut.const.TextProcessorSettings.is_maybe_number` | دالة |
| `جروت_كونست_نص_بروسيسور_سيتينجس_هل_ميب_كورينسي` | `gruut.const.TextProcessorSettings.is_maybe_currency` | دالة |
| `جروت_كونست_نص_بروسيسور_سيتينجس_هل_ميب_وقت` | `gruut.const.TextProcessorSettings.is_maybe_time` | دالة |
| `جروت_كونست_نهاية_يليمينت` | `gruut.const.EndElement` | دالة |
| `جروت_كونست_نود` | `gruut.const.Node` | دالة |
| `جروت_كونست_وقت` | `gruut.const.Time` | دالة |
| `جروت_كونست_يجنور_نود` | `gruut.const.IgnoreNode` | دالة |
| `جروت_كونست_يملك_ديجيت` | `gruut.const.has_digit` | دالة |
| `جروت_كونست_ينتيربريت_اس` | `gruut.const.InterpretAs` | دالة |
| `جروت_كونست_ينتيربريت_اس_فورمات` | `gruut.const.InterpretAsFormat` | دالة |
| `جروت_كونست_ينلين_ليكسيكون` | `gruut.const.InlineLexicon` | دالة |
| `جروت_لانج_ارابيك_بر_بروسيس_نص` | `gruut.lang.ArabicPreProcessText` | دالة |
| `جروت_لانج_اكابا_ين_فوكال` | `gruut.lang.acaba_en_vocal` | دالة |
| `جروت_لانج_بوست_بريفيكس_وك` | `gruut.lang.post_prefix_ok` | دالة |
| `جروت_لانج_ترانسكريبسيو` | `gruut.lang.Transcripcio` | دالة |
| `جروت_لانج_ترانسكريبسيو_اكسينتوا_موت` | `gruut.lang.Transcripcio.accentua_mot` | دالة |
| `جروت_لانج_ترانسكريبسيو_بارتيكس_موت` | `gruut.lang.Transcripcio.parteix_mot` | دالة |
| `جروت_لانج_ترانسكريبسيو_تراكتا_بريفيكسوس` | `gruut.lang.Transcripcio.tracta_prefixos` | دالة |
| `جروت_لانج_ترانسكريبسيو_تروبا_اكسينت_تونيك_موت` | `gruut.lang.Transcripcio.troba_accent_tonic_mot` | دالة |
| `جروت_لانج_ترانسكريبسيو_تروبا_نوكليس_موت` | `gruut.lang.Transcripcio.troba_nuclis_mot` | دالة |
| `جروت_لانج_ترانسكريبسيو_دوتز_تيرم` | `gruut.lang.Transcripcio.dotze_term` | دالة |
| `جروت_لانج_ترانسكريبسيو_ستريس_تونيك` | `gruut.lang.Transcripcio.stress_tonic` | دالة |
| `جروت_لانج_ترانسكريبسيو_ستريس_كلمة` | `gruut.lang.Transcripcio.stress_word` | دالة |
| `جروت_لانج_ترانسكريبسيو_سيجمينتا` | `gruut.lang.Transcripcio.segmenta` | دالة |
| `جروت_لانج_ترانسكريبسيو_سيلابا_اكسينتوا_موت` | `gruut.lang.Transcripcio.sillaba_accentua_mot` | دالة |
| `جروت_لانج_ترانسكريبسيو_كاريجا_يكسك_اكسينت` | `gruut.lang.Transcripcio.carrega_exc_accent` | دالة |
| `جروت_لانج_ترانسكريبسيو_كاريجا_ينيسجرام` | `gruut.lang.Transcripcio.carrega_einesgram` | دالة |
| `جروت_لانج_ترانسكريبسيو_نو_يس_نوم_مينت` | `gruut.lang.Transcripcio.no_es_nom_ment` | دالة |
| `جروت_لانج_ترانسكريبسيو_نورماليز_كلمة` | `gruut.lang.Transcripcio.normalize_word` | دالة |
| `جروت_لانج_ترانسكريبسيو_يس_ادفيربي` | `gruut.lang.Transcripcio.es_adverbi` | دالة |
| `جروت_لانج_ترانسكريبسيو_يس_يكسك_اكسينت` | `gruut.lang.Transcripcio.es_exc_accent` | دالة |
| `جروت_لانج_ترانسكريبسيو_يناجرام` | `gruut.lang.Transcripcio.einagram` | دالة |
| `جروت_لانج_جزء` | `gruut.lang.Part` | دالة |
| `جروت_لانج_جزء_اسحب_باك` | `gruut.lang.Part.pop_back` | دالة |
| `جروت_لانج_جزء_اسحب_فرونت` | `gruut.lang.Part.pop_front` | دالة |
| `جروت_لانج_جزء_بوش_باك` | `gruut.lang.Part.push_back` | دالة |
| `جروت_لانج_جزء_تشاريدكسيلفينال` | `gruut.lang.Part.charidxsilfinal` | دالة |
| `جروت_لانج_جزء_تشاريدكسيليني` | `gruut.lang.Part.charidxsilini` | دالة |
| `جروت_لانج_جزء_تونيكا` | `gruut.lang.Part.tonica` | دالة |
| `جروت_لانج_جزء_تيكستسيلفينال` | `gruut.lang.Part.textsilfinal` | دالة |
| `جروت_لانج_جزء_تيكستسيليني` | `gruut.lang.Part.textsilini` | دالة |
| `جروت_لانج_جزء_تيكستفينال` | `gruut.lang.Part.textfinal` | دالة |
| `جروت_لانج_جزء_تيكستينيسي` | `gruut.lang.Part.textinici` | دالة |
| `جروت_لانج_جزء_جرافنوكلي` | `gruut.lang.Part.grafnucli` | دالة |
| `جروت_لانج_جزء_حجم` | `gruut.lang.Part.size` | دالة |
| `جروت_لانج_جزء_سيل` | `gruut.lang.Part.sil` | دالة |
| `جروت_لانج_جزء_سيلس` | `gruut.lang.Part.sils` | دالة |
| `جروت_لانج_جزء_نص` | `gruut.lang.Part.text` | دالة |
| `جروت_لانج_جزء_يدكسجرافنوكلي` | `gruut.lang.Part.idxgrafnucli` | دالة |
| `جروت_لانج_جزء_يمبتي` | `gruut.lang.Part.empty` | دالة |
| `جروت_لانج_جلب_ار_سيتينجس` | `gruut.lang.get_ar_settings` | دالة |
| `جروت_لانج_جلب_بت_سيتينجس` | `gruut.lang.get_pt_settings` | دالة |
| `جروت_لانج_جلب_دي_سيتينجس` | `gruut.lang.get_de_settings` | دالة |
| `جروت_لانج_جلب_رو_سيتينجس` | `gruut.lang.get_ru_settings` | دالة |
| `جروت_لانج_جلب_زه_سيتينجس` | `gruut.lang.get_zh_settings` | دالة |
| `جروت_لانج_جلب_سف_سيتينجس` | `gruut.lang.get_sv_settings` | دالة |
| `جروت_لانج_جلب_سو_سيتينجس` | `gruut.lang.get_sw_settings` | دالة |
| `جروت_لانج_جلب_سيتينجس` | `gruut.lang.get_settings` | دالة |
| `جروت_لانج_جلب_فا_سيتينجس` | `gruut.lang.get_fa_settings` | دالة |
| `جروت_لانج_جلب_فر_سيتينجس` | `gruut.lang.get_fr_settings` | دالة |
| `جروت_لانج_جلب_كا_سيتينجس` | `gruut.lang.get_ca_settings` | دالة |
| `جروت_لانج_جلب_كس_سيتينجس` | `gruut.lang.get_cs_settings` | دالة |
| `جروت_لانج_جلب_لب_سيتينجس` | `gruut.lang.get_lb_settings` | دالة |
| `جروت_لانج_جلب_نل_سيتينجس` | `gruut.lang.get_nl_settings` | دالة |
| `جروت_لانج_جلب_يت_سيتينجس` | `gruut.lang.get_it_settings` | دالة |
| `جروت_لانج_جلب_يس_سيتينجس` | `gruut.lang.get_es_settings` | دالة |
| `جروت_لانج_جلب_ين_وس_سيتينجس` | `gruut.lang.get_en_us_settings` | دالة |
| `جروت_لانج_جيكف_سوف` | `gruut.lang.gicf_suf` | دالة |
| `جروت_لانج_ديفثونج_يف_نيديد` | `gruut.lang.diphthong_if_needed` | دالة |
| `جروت_لانج_ديليد_جرافيميس_إلى_فونيميس` | `gruut.lang.DelayedGraphemesToPhonemes` | دالة |
| `جروت_لانج_ديليد_جزء_من_سبيتش_تاجير` | `gruut.lang.DelayedPartOfSpeechTagger` | دالة |
| `جروت_لانج_ديليد_سقليت_فونيميزير` | `gruut.lang.DelayedSqlitePhonemizer` | دالة |
| `جروت_لانج_سيلابا` | `gruut.lang.Sillaba` | دالة |
| `جروت_لانج_سيلابا_اسحب_باك` | `gruut.lang.Sillaba.pop_back` | دالة |
| `جروت_لانج_سيلابا_اسحب_فرونت` | `gruut.lang.Sillaba.pop_front` | دالة |
| `جروت_لانج_سيلابا_اسكتونيكا` | `gruut.lang.Sillaba.asktonica` | دالة |
| `جروت_لانج_سيلابا_الوفون` | `gruut.lang.Sillaba.allofon` | دالة |
| `جروت_لانج_سيلابا_الوفونس` | `gruut.lang.Sillaba.allofons` | دالة |
| `جروت_لانج_سيلابا_بوش_باك` | `gruut.lang.Sillaba.push_back` | دالة |
| `جروت_لانج_سيلابا_بوش_فرونت` | `gruut.lang.Sillaba.push_front` | دالة |
| `جروت_لانج_سيلابا_تونيكا` | `gruut.lang.Sillaba.tonica` | دالة |
| `جروت_لانج_سيلابا_جرافنوك` | `gruut.lang.Sillaba.grafnuc` | دالة |
| `جروت_لانج_سيلابا_جلب_جرافنوك` | `gruut.lang.Sillaba.get_grafnuc` | دالة |
| `جروت_لانج_سيلابا_جلب_فونوك` | `gruut.lang.Sillaba.get_fonnuc` | دالة |
| `جروت_لانج_سيلابا_جلب_نص` | `gruut.lang.Sillaba.get_text` | دالة |
| `جروت_لانج_سيلابا_جلب_نص_عند_فهرس` | `gruut.lang.Sillaba.get_text_at_index` | دالة |
| `جروت_لانج_سيلابا_سيزيتيكست` | `gruut.lang.Sillaba.sizetext` | دالة |
| `جروت_لانج_سيلابا_فونوك` | `gruut.lang.Sillaba.fonnuc` | دالة |
| `جروت_لانج_سيلابا_نومفونس` | `gruut.lang.Sillaba.numfons` | دالة |
| `جروت_لانج_سيلابا_يس_سيل_تونيكا` | `gruut.lang.Sillaba.es_sil_tonica` | دالة |
| `جروت_لانج_سيلابا_يمبتي` | `gruut.lang.Sillaba.empty` | دالة |
| `جروت_لانج_فا_بوست_بروسيس_سينتينك` | `gruut.lang.fa_post_process_sentence` | دالة |
| `جروت_لانج_فارسي_جزء_من_سبيتش_تاجير` | `gruut.lang.FarsiPartOfSpeechTagger` | دالة |
| `جروت_لانج_فر_بوست_بروسيس_سينتينك` | `gruut.lang.fr_post_process_sentence` | دالة |
| `جروت_لانج_فر_هل_فويل` | `gruut.lang.fr_is_vowel` | دالة |
| `جروت_لانج_فر_يملك_سيلينت_كونسونانت` | `gruut.lang.fr_has_silent_consonant` | دالة |
| `جروت_لانج_فوسيون_يف_نيديد` | `gruut.lang.fusion_if_needed` | دالة |
| `جروت_لانج_فوكال` | `gruut.lang.vocal` | دالة |
| `جروت_لانج_فونيم_هل_ستريسيد_فويل` | `gruut.lang.phoneme_is_stressed_vowel` | دالة |
| `جروت_لانج_فونيم_هل_فويل` | `gruut.lang.phoneme_is_vowel` | دالة |
| `جروت_لانج_فونيم_هل_نيوترال_فويل` | `gruut.lang.phoneme_is_neutral_vowel` | دالة |
| `جروت_لانج_فونيم_هل_هيغ_ستريسيد_فويل` | `gruut.lang.phoneme_is_high_stressed_vowel` | دالة |
| `جروت_لانج_فونيم_هل_هيغ_فويل` | `gruut.lang.phoneme_is_high_vowel` | دالة |
| `جروت_لانج_فونيم_هل_هيغ_ونستريسيد_فويل` | `gruut.lang.phoneme_is_high_unstressed_vowel` | دالة |
| `جروت_لانج_فونيم_هل_ونستريسيد_فويل` | `gruut.lang.phoneme_is_unstressed_vowel` | دالة |
| `جروت_لانج_كا_بوست_بروسيس_سينتينك` | `gruut.lang.ca_post_process_sentence` | دالة |
| `جروت_لانج_كاتالان_بر_بروسيس_نص` | `gruut.lang.CatalanPreProcessText` | دالة |
| `جروت_لانج_موت_نوكليس` | `gruut.lang.MotNuclis` | دالة |
| `جروت_لانج_موت_نوكليس_تروبا_نوكليس_موت` | `gruut.lang.MotNuclis.troba_nuclis_mot` | دالة |
| `جروت_لانج_موت_نوكليس_حجم` | `gruut.lang.MotNuclis.size` | دالة |
| `جروت_لانج_موت_نوكليس_حمّل_ينسيب` | `gruut.lang.MotNuclis.load_insep` | دالة |
| `جروت_لانج_موت_نوكليس_سيبارا_سيلابيس` | `gruut.lang.MotNuclis.separa_sillabes` | دالة |
| `جروت_لانج_موت_نوكليس_موت` | `gruut.lang.MotNuclis.mot` | دالة |
| `جروت_لانج_موت_نوكليس_نوكلي` | `gruut.lang.MotNuclis.nucli` | دالة |
| `جروت_لانج_موت_نوكليس_نوكليس` | `gruut.lang.MotNuclis.nuclis` | دالة |
| `جروت_لانج_موت_نوكليس_يمبتي` | `gruut.lang.MotNuclis.empty` | دالة |
| `جروت_لانج_موت_نوكليس_ينسيبارابل` | `gruut.lang.MotNuclis.inseparable` | دالة |
| `جروت_لانج_نوكليتيكا` | `gruut.lang.nuclitica` | دالة |
| `جروت_لانج_يدينتيفي_لانج` | `gruut.lang.identify_lang` | دالة |
| `جروت_لانج_يليسيون_يف_نيديد` | `gruut.lang.elision_if_needed` | دالة |
| `جروت_لانج_ين_بارس_وقت` | `gruut.lang.en_parse_time` | دالة |
| `جروت_لانج_ين_جلب_ترتيبي` | `gruut.lang.en_get_ordinal` | دالة |
| `جروت_لانج_ين_فيرباليز_وقت` | `gruut.lang.en_verbalize_time` | دالة |
| `جروت_لانج_ين_هل_ميب_تاريخ` | `gruut.lang.en_is_maybe_date` | دالة |
| `جروت_لانج_ين_هل_ميب_وقت` | `gruut.lang.en_is_maybe_time` | دالة |
| `جروت_لانج_ين_هل_ينيتياليسم` | `gruut.lang.en_is_initialism` | دالة |
| `جروت_ليكسيكون_2_دب_مين` | `gruut.lexicon2db.main` | دالة |
| `جروت_نص_بروسيسور_نص_بروسيسور` | `gruut.text_processor.TextProcessor` | دالة |
| `جروت_نص_بروسيسور_نص_بروسيسور_بروسيس` | `gruut.text_processor.TextProcessor.process` | دالة |
| `جروت_نص_بروسيسور_نص_بروسيسور_بوست_بروسيس_جراف` | `gruut.text_processor.TextProcessor.post_process_graph` | دالة |
| `جروت_نص_بروسيسور_نص_بروسيسور_جلب_سيتينجس` | `gruut.text_processor.TextProcessor.get_settings` | دالة |
| `جروت_نص_بروسيسور_نص_بروسيسور_سينتينسيس` | `gruut.text_processor.TextProcessor.sentences` | دالة |
| `جروت_نص_بروسيسور_نص_بروسيسور_كلمات` | `gruut.text_processor.TextProcessor.words` | دالة |
| `جروت_هل_لانجواج_سوبورتيد` | `gruut.is_language_supported` | دالة |
| `جروت_وتيلس_اتريب_نو_ناميسباك` | `gruut.utils.attrib_no_namespace` | دالة |
| `جروت_وتيلس_احذف_نون_كلمة_تشارس` | `gruut.utils.remove_non_word_chars` | دالة |
| `جروت_وتيلس_برينت_جراف` | `gruut.utils.print_graph` | دالة |
| `جروت_وتيلس_بيبيلين_ترانسفورم` | `gruut.utils.pipeline_transform` | دالة |
| `جروت_وتيلس_بيبيلين_ترانسفورم_نافذة` | `gruut.utils.pipeline_transform_window` | دالة |
| `جروت_وتيلس_بيبيلين_قسّم` | `gruut.utils.pipeline_split` | دالة |
| `جروت_وتيلس_بيرويس` | `gruut.utils.pairwise` | دالة |
| `جروت_وتيلس_تاج_نو_ناميسباك` | `gruut.utils.tag_no_namespace` | دالة |
| `جروت_وتيلس_جد_لانج_دير` | `gruut.utils.find_lang_dir` | دالة |
| `جروت_وتيلس_جراوبير` | `gruut.utils.grouper` | دالة |
| `جروت_وتيلس_جلب_كورينسي_ناميس` | `gruut.utils.get_currency_names` | دالة |
| `جروت_وتيلس_حمّل_ليكسيكون` | `gruut.utils.load_lexicon` | دالة |
| `جروت_وتيلس_ريسولف_لانج` | `gruut.utils.resolve_lang` | دالة |
| `جروت_وتيلس_ليفيس` | `gruut.utils.leaves` | دالة |
| `جروت_وتيلس_منزلق_نافذة` | `gruut.utils.sliding_window` | دالة |
| `جروت_وتيلس_ميب_قسّم_يبا` | `gruut.utils.maybe_split_ipa` | دالة |
| `جروت_وتيلس_نص_اند_يليمينتس` | `gruut.utils.text_and_elements` | دالة |
| `جروت_ج_2_ب_EPS_فونيم` | `gruut.g2p.EPS_PHONEME` | ثابت |
| `جروت_ج_2_ب_فونيم_JOIN` | `gruut.g2p.PHONEME_JOIN` | ثابت |
| `جروت_فونيميز_سقليت_فونيميزير_افتراضي_ROLE` | `gruut.phonemize.SqlitePhonemizer.DEFAULT_ROLE` | ثابت |
| `جروت_كونست_DATA_PROP` | `gruut.const.DATA_PROP` | ثابت |
| `جروت_كونست_SSML_بارسينج_حالة_IN_WORD` | `gruut.const.SSMLParsingState.IN_WORD` | ثابت |
| `جروت_كونست_SSML_بارسينج_حالة_IN_ليكسيكون` | `gruut.const.SSMLParsingState.IN_LEXICON` | ثابت |
| `جروت_كونست_SSML_بارسينج_حالة_IN_ليكسيكون_جرافيم` | `gruut.const.SSMLParsingState.IN_LEXICON_GRAPHEME` | ثابت |
| `جروت_كونست_SSML_بارسينج_حالة_IN_ليكسيكون_فونيم` | `gruut.const.SSMLParsingState.IN_LEXICON_PHONEME` | ثابت |
| `جروت_كونست_SSML_بارسينج_حالة_افتراضي` | `gruut.const.SSMLParsingState.DEFAULT` | ثابت |
| `جروت_كونست_بريك_نوع_MAJOR` | `gruut.const.BreakType.MAJOR` | ثابت |
| `جروت_كونست_بريك_نوع_MINOR` | `gruut.const.BreakType.MINOR` | ثابت |
| `جروت_كونست_كلمة_رول_افتراضي` | `gruut.const.WordRole.DEFAULT` | ثابت |
| `جروت_كونست_كلمة_رول_ليتير` | `gruut.const.WordRole.LETTER` | ثابت |
| `جروت_كونست_ينتيربريت_اس_DATE` | `gruut.const.InterpretAs.DATE` | ثابت |
| `جروت_كونست_ينتيربريت_اس_SPELL_OUT` | `gruut.const.InterpretAs.SPELL_OUT` | ثابت |
| `جروت_كونست_ينتيربريت_اس_TIME` | `gruut.const.InterpretAs.TIME` | ثابت |
| `جروت_كونست_ينتيربريت_اس_WORD` | `gruut.const.InterpretAs.WORD` | ثابت |
| `جروت_كونست_ينتيربريت_اس_رقم` | `gruut.const.InterpretAs.NUMBER` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_DMY` | `gruut.const.InterpretAsFormat.DATE_DMY` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_DMY_ترتيبي` | `gruut.const.InterpretAsFormat.DATE_DMY_ORDINAL` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_DM_ترتيبي` | `gruut.const.InterpretAsFormat.DATE_DM_ORDINAL` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_MD` | `gruut.const.InterpretAsFormat.DATE_MD` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_MDY` | `gruut.const.InterpretAsFormat.DATE_MDY` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_MDY_ترتيبي` | `gruut.const.InterpretAsFormat.DATE_MDY_ORDINAL` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_MD_ترتيبي` | `gruut.const.InterpretAsFormat.DATE_MD_ORDINAL` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_MY` | `gruut.const.InterpretAsFormat.DATE_MY` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_Y` | `gruut.const.InterpretAsFormat.DATE_Y` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_YM` | `gruut.const.InterpretAsFormat.DATE_YM` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_YMD` | `gruut.const.InterpretAsFormat.DATE_YMD` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_DATE_YMD_ترتيبي` | `gruut.const.InterpretAsFormat.DATE_YMD_ORDINAL` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_رقم_YEAR` | `gruut.const.InterpretAsFormat.NUMBER_YEAR` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_رقم_ترتيبي` | `gruut.const.InterpretAsFormat.NUMBER_ORDINAL` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_رقم_ديجيتس` | `gruut.const.InterpretAsFormat.NUMBER_DIGITS` | ثابت |
| `جروت_كونست_ينتيربريت_اس_فورمات_رقم_كاردينال` | `gruut.const.InterpretAsFormat.NUMBER_CARDINAL` | ثابت |
| `جروت_كونست_ينتيربريت_اس_كورينسي` | `gruut.const.InterpretAs.CURRENCY` | ثابت |
| `جروت_لانج_DATA_PROP` | `gruut.lang.DATA_PROP` | ثابت |
| `جروت_نص_بروسيسور_DATA_PROP` | `gruut.text_processor.DATA_PROP` | ثابت |
| `جروت_نص_بروسيسور_افتراضي_ليكسيكون_ID` | `gruut.text_processor.DEFAULT_LEXICON_ID` | ثابت |
| `جروت_وتيلس_DATA_PROP` | `gruut.utils.DATA_PROP` | ثابت |
