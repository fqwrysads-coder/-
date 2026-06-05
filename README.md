<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تطبيق ملخص أحكام التلاوة</title>
    <style>
        :root {
            --primary-color: #1b4d3e; /* أخضر إسلامي فاخر */
            --secondary-color: #cda250; /* ذهبي هادئ */
            --accent-color: #eef5f1; /* خلفية كارتات لطيفة */
            --text-dark: #2c3e50;
            --text-light: #ffffff;
            --shadow: 0 4px 15px rgba(0,0,0,0.08);
            --transition: all 0.3s ease;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f7f9f6;
            color: var(--text-dark);
            line-height: 1.8;
            padding-bottom: 60px;
        }

        /* الهيدر / رأس التطبيق */
        header {
            background: linear-gradient(135deg, var(--primary-color), #2a6955);
            color: var(--text-light);
            padding: 30px 20px;
            text-align: center;
            border-bottom: 5px solid var(--secondary-color);
            box-shadow: var(--shadow);
        }

        header h1 {
            font-size: 24px;
            margin-bottom: 8px;
            color: var(--secondary-color);
        }

        header p {
            font-size: 14px;
            opacity: 0.9;
        }

        .container {
            max-width: 900px;
            margin: 20px auto;
            padding: 0 15px;
        }

        /* الكارتات والأقسام */
        .section-card {
            background-color: #ffffff;
            border-radius: 12px;
            padding: 25px;
            margin-bottom: 25px;
            box-shadow: var(--shadow);
            border-right: 5px solid var(--primary-color);
            transition: var(--transition);
        }

        .section-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.12);
        }

        h2 {
            color: var(--primary-color);
            font-size: 20px;
            margin-bottom: 15px;
            border-bottom: 2px solid #eff3f0;
            padding-bottom: 8px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        h3 {
            color: #2a6955;
            font-size: 17px;
            margin: 15px 0 10px 0;
        }

        /* القوائم والمميزات */
        ul {
            list-style: none;
            margin-right: 10px;
        }

        li {
            position: relative;
            padding-right: 25px;
            margin-bottom: 10px;
        }

        li::before {
            content: "✦";
            position: absolute;
            right: 0;
            color: var(--secondary-color);
            font-weight: bold;
        }

        .nested-list {
            margin-right: 20px;
            background-color: var(--accent-color);
            padding: 10px 15px;
            border-radius: 8px;
            margin-top: 5px;
        }

        .nested-list li::before {
            content: "•";
            color: var(--primary-color);
        }

        /* الجداول */
        .table-responsive {
            overflow-x: auto;
            margin: 20px 0;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: right;
            font-size: 15px;
        }

        th {
            background-color: var(--primary-color);
            color: var(--text-light);
            padding: 12px;
            font-weight: 600;
        }

        td {
            padding: 12px;
            border-bottom: 1px solid #e1e8e4;
            background-color: #fff;
        }

        tr:nth-child(even) td {
            background-color: #fafdfa;
        }

        /* القواعد والرموز التوضيحية */
        .formula-box {
            background: linear-gradient(45deg, #f4f7f5, #eef5f1);
            border: 1px dashed var(--primary-color);
            padding: 15px;
            border-radius: 8px;
            text-align: center;
            font-size: 18px;
            font-weight: bold;
            color: var(--primary-color);
            margin: 15px 0;
            letter-spacing: 1px;
        }

        .example-badge {
            background-color: #e67e22;
            color: white;
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 12px;
            display: inline-block;
            margin-right: 5px;
        }

        .verse-style {
            background-color: #fffbf3;
            border-right: 4px solid var(--secondary-color);
            padding: 15px;
            font-style: italic;
            text-align: center;
            font-size: 16px;
            color: #5d4037;
            margin: 15px 0;
            border-radius: 4px;
        }

        .alert-note {
            background-color: #fff3cd;
            border-right: 4px solid #ffc107;
            padding: 12px;
            border-radius: 4px;
            font-size: 14px;
            margin-top: 10px;
        }

        footer {
            text-align: center;
            padding: 20px;
            font-size: 12px;
            background-color: var(--primary-color);
            color: var(--text-light);
            position: fixed;
            bottom: 0;
            width: 100%;
            border-top: 3px solid var(--secondary-color);
        }

        /* تأثيرات الأزرار للتنقل السريع (إن وُجدت مستقبلاً) */
        .badge-info {
            background-color: var(--primary-color);
            color: white;
            padding: 3px 8px;
            border-radius: 12px;
            font-size: 11px;
            font-weight: normal;
        }
    </style>
</head>
<body>

    <header>
        <h1>تطبيق ملخص أحكام التلاوة</h1>
        <p>المنهج الوزاري العراقي المعتمد | مادة التربية الإسلامية للصف السادس الإعدادي (العلمي والأدبي)</p>
    </header>

    <div class="container">

        <div class="section-card">
            <h2>أولاً: المفاهيم الأساسية والتعاريف المنهجية <span class="badge-info">مهم وزاري</span></h2>
            <p style="margin-bottom: 15px; color: #555;">تعد التفرقة بين النون الساكنة والتنوين من أهم الركائز الأساسية، وغالباً ما ترد في الامتحانات على هيئة سؤال مقارنة (ما الفرق بين النون الساكنة والتنوين؟).</p>
            
            <h3>1. النون الساكنة</h3>
            <p>هي حرف أصيل خاوٍ من الحركات الثلاث (الفتحة، الضمة، الكسرة)؛ أي أنها نون ثابتة فوقها علامة السكون أو مجردة منها لغرض التلاوة. وخصائصها هي:</p>
            <ul>
                <li>تلفظ نوناً ساكنةً واضحةً في حالة الوصل وفي حالة الوقف.</li>
                <li>تكون ثابتة في الخط واللفظ (تكتب نوناً وتلفظ نوناً).</li>
                <li>تأتي في وسط الكلمة أو في آخرها.</li>
                <li>توجد في الأسماء والأفعال والحروف، مثل:
                    <div class="nested-list">
                        <li>في الأسماء: <strong>(مَنْهُمْ)</strong></li>
                        <li>في الأفعال: <strong>(أَنْعَمْتَ)</strong></li>
                        <li>في الحروف: <strong>(عَنْهُمْ، مِنْ)</strong></li>
                    </div>
                </li>
            </ul>

            <h3>2. التنوين</h3>
            <p>هو نون ساكنة زائدة تلحق آخر الاسم حصراً لغرض التمكين، وتتحقق من خلال الحركة المضعفة في أواخر الكلمات النحوية ولها الخصائص التالية:</p>
            <ul>
                <li>تلفظ نوناً ساكنة في حالة الوصل فقط، وتسقط في حالة الوقف (يُستبدل تنوين الفتح بألف مدية، وتنوين الضم والكسر بالسكون الكامن).</li>
                <li>ثابتة في اللفظ دون الخط (تلفظ نوناً ولكنها لا تكتب حرف نون بل حركات مضاعفة).</li>
                <li>لا تأتي إلا في أواخر الأسماء حصراً (لا تأتي في الأفعال أو الحروف مطلقاً)، مثل: <strong>(كِتَابٌ، عَلِيمًا)</strong>.</li>
            </ul>
        </div>

        <div class="section-card">
            <h2>ثانياً: مقارنة منهجية وزارية</h2>
            <p style="color:#555; margin-bottom:10px;">الجدول التالي يلخص الفروقات الجوهرية المطلوبة وزارياً للحصول على الدرجة الكاملة:</p>
            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th style="width: 50%;">النون الساكنة</th>
                            <th style="width: 50%;">التنوين</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>حرف أصلي من الحروف الهجائية للكلمة (أو زائد بنيوي).</td>
                            <td>حركة زائدة تلحق آخر الكلمة وليست حرفاً أصلياً.</td>
                        </tr>
                        <tr>
                            <td>تكون ثابتة في اللفظ وفي الخط (تنطق وتكتب نوناً).</td>
                            <td>تكون ثابتة في اللفظ دون الخط (تنطق نوناً وتكتب حركة).</td>
                        </tr>
                        <tr>
                            <td>تثبت في الوصل وفي الوقف.</td>
                            <td>تثبت في الوصل وتسقط عند الوقف.</td>
                        </tr>
                        <tr>
                            <td>تأتي في وسط الكلمة أو في آخرها.</td>
                            <td>لا تقع إلا في آخر الكلمة (الطرف).</td>
                        </tr>
                        <tr>
                            <td>توجد في الأسماء والأفعال والحروف.</td>
                            <td>توجد في الأسماء فقط.</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <div class="section-card">
            <h2>ثالثاً: تفصيل أحكام النون الساكنة والتنوين</h2>
            <p>بحسب المنهج المقرر، للنون الساكنة والتنوين <strong>أربعة أحكام</strong> تبعاً للحرف الهجائي الذي يقع بعدها مباشرة:</p>

            <h3>1. حكم الإظهار (الإظهار الحلقي)</h3>
            <p><strong>تعريفه المنهجي:</strong> هو إخراج النون الساكنة أو التنوين من مخرجهما الطبيعي (من اللسان) نطقاً واضحاً فصيحاً من غير غنة ظاهرة متصلة بهما، فيقرع اللسان مخرجهما إذا جاء بعدهما أحد حروف الحلق الستة.</p>
            <p><strong>حروف الإظهار:</strong> ستة حروف مجموعة في أوائل كلمات العبارة المشهورة:</p>
            <div class="verse-style">"أخي هاك علماً حازه غير خاسر"<br>الحروف هي: [ أ ، هـ ، ع ، ح ، غ ، خ ]</div>
            
            <strong>أمثلة تفصيلية:</strong>
            <ul>
                <li><strong>عَذَابٌ أَلِيمٌ:</strong> جاء تنوين الضم وبعده حرف الألف (أ) في بداية الكلمة الثانية. <span class="example-badge">الحكم: إظهار التنوين</span></li>
                <li><strong>مِنْ عَمَلٍ:</strong> جاءت النون الساكنة وبعدها حرف العين (ع) في بداية الكلمة الثانية. <span class="example-badge">الحكم: إظهار النون الساكنة</span></li>
                <li><strong>مِنْهُمْ:</strong> جاءت النون الساكنة وبعدها حرف الهاء (هـ) في كلمة واحدة. <span class="example-badge">الحكم: إظهار النون الساكنة</span></li>
            </ul>

            <h3 style="margin-top:25px;">2. حكم الإقلاب</h3>
            <p><strong>تعريفه المنهجي:</strong> هو قلب النون الساكنة أو التنوين ميماً مخفاة لفظاً لا خطاً إذا جاء بعدها حرف (الباء)، مع بقاء الغنة ظاهرة بمقدار حركتين.</p>
            <div class="alert-note"><strong>تعريف الغنة:</strong> صوت رخيم يخرج من التجويف الأنفي (الخيشومي) بمقدار حركتين.</div>
            <p><strong>حرف الإقلاب:</strong> له حرف واحد فقط وهو <strong>[ ب ]</strong>.</p>
            
            <p style="margin-top:10px;"><strong>آلية حدوث الإقلاب (القواعد المنهجية):</strong></p>
            <ul>
                <li><strong>مع النون الساكنة (في كلمة أو كلمتين):</strong> 
                    <div class="formula-box">نون ساكنة (ن) + باء (ب) ← ميم (م) + باء (ب)</div>
                    مثال كلمة واحدة: <strong>يُنْبِتُ</strong> ← تلفظ تلاوةً: <strong>يُمْبِتُ</strong> (مع الغنة وتقليل كبسة الشفتين).
                </li>
                <li><strong>مع التنوين (لا يكون إلا في كلمتين):</strong>
                    <div class="formula-box">تنوين + باء (ب) ← ميم مخفاة ساكنة بغنة</div>
                    أمثلة:
                    <br>- <strong>سَمِيعًا بَصِيرًا</strong> ← تلفظ تلاوةً: <strong>سَمِيعامُ بَصِيرًا</strong>
                    <br>- <strong>سَمِيعٌ بَصِيرٌ</strong> ← تلفظ تلاوةً: <strong>سَمِيعُمْ بَصِيرٌ</strong>
                </li>
            </ul>
        </div>

        <div class="section-card">
            <h2>رابعاً: حكم الإدغام</h2>
            <p><strong>تعريف الإدغام في المنهج:</strong> هو قلب النون الساكنة أو التنوين في آخر الكلمة الأولى إلى جنس أحد حروف (يرملون) في أول الكلمة الثانية، ليصبحا حرفاً واحداً مشدداً.</p>
            <p><strong>شرط الإدغام:</strong> لا يقع الإدغام إلا في <strong>كلمتين</strong>.</p>
            <div class="alert-note"><strong>تنبيه (الإظهار المطلق):</strong> إذا وقع حرف الإدغام بعد النون الساكنة في كلمة واحدة، وجب إظهار النون وسمي إظهاراً مطلقاً كما في الكلمات المنهجية الأربع: <strong>(دنيا، قنوان، صنوان، بنيان)</strong>.</div>
            
            <h3 style="margin-top:20px;">أقسام الإدغام:</h3>
            <ul>
                <li><strong>1. الإدغام بغنة:</strong> يكون إذا جاء بعد النون الساكنة أو التنوين أحد أحرف كلمة <strong>(ينمو)</strong> [ ي، ن، م، و ].
                    <br>أمثلة: <strong>لَنْ يَنال</strong> (تلفظ: لَّيَنال)، <strong>رحيم ودود</strong> (يدغم التنوين بالواو لفظاً مع الغنة).
                </li>
                <li><strong>2. الإدغام من دون غنة (الإدغام التام):</strong> يكون إذا جاء بعد النون الساكنة أو التنوين أحد الحرفين <strong>(الراء واللام - ر، ل)</strong> وفيه تذوب النون أو التنوين تماماً دون ترك غنة.
                    <br>أمثلة: <strong>مِنْ رَبِّهِم</strong> (تلفظ: مِرَّبِّهِم مشددة بدون غنة).
                </li>
            </ul>

            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>نوع الإدغام</th>
                            <th>حروفه</th>
                            <th>مثال مع النون الساكنة</th>
                            <th>مثال مع التنوين</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><strong>إدغام بغنة</strong></td>
                            <td>ي ، ن ، م ، و (ينمو)</td>
                            <td>لَنْ يَنَالَ</td>
                            <td>رحيم ودود</td>
                        </tr>
                        <tr>
                            <td><strong>إدغام بدون غنة</strong></td>
                            <td>ر ، ل</td>
                            <td>مِنْ رَبِّهِم</td>
                            <td>غفور رحيم</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <div class="section-card">
            <h2>خامساً: حكم الإخفاء</h2>
            <p><strong>تعريف الإخفاء في المنهج:</strong> هو النطق بالنون الساكنة والتنوين خالية من التشديد، وسطاً بين الإظهار والإدغام مع الغنة (أي إخفاء معظم لفظ النون الساكنة والتنوين) إذا جاء بعدهما أحد حروف الإخفاء الخمسة عشر.</p>
            <p><strong>حروف الإخفاء:</strong> خمسة عشر حرفاً مجموعة في أوائل كلمات البيت الشعري الشهير:</p>
            <div class="verse-style">صِفْ ذَا تَنَا كَمْ جَادَ شَخْصٌ قَدْ سَمَا ... دُمْ طَيِّباً زِدْ فِي تُقَى ضَعْ ظَالِمَا</div>
            <p style="text-align: center; font-weight: bold; color: var(--primary-color);">الحروف هي: (ص، ذ، ث، ك، ج، ش، ق، س، د، ط، ز، ف، ت، ض، ظ)</p>
            <p style="margin-top: 10px;">يقع الإخفاء في <strong>كلمة واحدة</strong> أو في <strong>كلمتين</strong>.</p>

            <h3 style="margin-top:20px;">نماذج من التعليلات الوزارية المهمة:</h3>
            <ul>
                <li><strong>النموذج الأول: مَنْ سَعَةٍ</strong>
                    <br><strong>الحكم:</strong> إخفاء.
                    <br><strong>السبب المنهجي:</strong> لأن النون الساكنة في كلمة (مَنْ) جاء بعدها حرف السين (في بداية كلمة سعة) وهو من حروف الإخفاء.
                    <div class="alert-note" style="background-color: #e3f2fd; border-right-color: #2196f3;">تنظير وزاري: يرجى الانتباه في الامتحان الوزاري إلى الحرف الحقيقي المكتوب للكلمة (هنا حرف السين).</div>
                </li>
                <li><strong>النموذج الثاني: عَمَلاً صَالِحاً</strong>
                    <br><strong>الحكم:</strong> إخفاء.
                    <br><strong>السبب المنهجي:</strong> التنوين في كلمة (عَمَلاً) حكمه الإخفاء لمجيء حرف الصاد بعدها في أول الكلمة الثانية (صَالِحاً)، وحرف الصاد هو أول حرف من كلمة (صِفْ) في البيت الشعري.
                </li>
            </ul>
        </div>

        <div class="section-card">
            <h2>سادساً: طريقة الإجابة والجدول الوزاري لبكالوريا السادس الإعدادي</h2>
            <p style="margin-bottom: 15px; color: #555;">عندما يأتي سؤال في الامتحان الوزاري "استخرِج أحكام النون الساكنة والتنوين"، يتم تنظيم الإجابة في جدول نموذجي كالتالي للحصول على الدرجة الكاملة:</p>
            
            <div class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th style="width: 5%;">ت</th>
                            <th style="width: 25%;">الكلمة أو النص القرآني</th>
                            <th style="width: 20%;">النون الساكنة / التنوين</th>
                            <th style="width: 15%;">الحكم</th>
                            <th style="width: 35%;">السبب المنهجي المدعم للكتاب</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>1</td>
                            <td><strong>لَنْ يَنَالَ</strong></td>
                            <td>نون ساكنة + ياء</td>
                            <td>إدغام بغنة</td>
                            <td>جاءت النون الساكنة في آخر الكلمة الأولى وبعدها حرف الياء وهو من أحرف (ينمو).</td>
                        </tr>
                        <tr>
                            <td>2</td>
                            <td><strong>رَحِيمٌ وَدُودٌ</strong></td>
                            <td>تنوين ضم + واو</td>
                            <td>إدغام بغنة</td>
                            <td>جاء التنوين في آخر الكلمة الأولى وبعده حرف الواو وهو من أحرف (ينمو).</td>
                        </tr>
                        <tr>
                            <td>3</td>
                            <td><strong>مِنْ رَبِّهِمْ</strong></td>
                            <td>نون ساكنة + راء</td>
                            <td>إدغام بدون غنة</td>
                            <td>جاءت النون الساكنة في آخر الكلمة الأولى وبعدها حرف الراء وهو من أحرف (ر، ل).</td>
                        </tr>
                        <tr>
                            <td>4</td>
                            <td><strong>مِنْ سَعَةٍ</strong></td>
                            <td>نون ساكنة + سين</td>
                            <td>إخفاء</td>
                            <td>جاءت النون الساكنة في آخر الكلمة الأولى وبعدها حرف السين وهو من حروف الإخفاء.</td>
                        </tr>
                        <tr>
                            <td>5</td>
                            <td><strong>عَمَلاً صَالِحاً</strong></td>
                            <td>تنوين فتح + صاد</td>
                            <td>إخفاء</td>
                            <td>جاء التنوين في آخر الكلمة الأولى وبعده حرف الصاد وهو من حروف الإخفاء.</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

    </div>

    <footer>
        وزارة التربية العراقية - المديرية العامة للمناهج | تطبيق ملخص أحكام التلاوة لطلبة السادس الإعدادي
    </footer>

</body>
</html>

