**Класс Grammar** - управляет разбором грамматики

public readonly Dictionary<string, Rule> Rules = new Dictionary<string, Rule>(); - словарь правил
public readonly Dictionary<string, NonTerminalCommon> AllNonTerminals = new Dictionary<string, NonTerminalCommon>(); - словарь нетерминалов
public readonly List<NonTerminal> AllCyclicSymbolOccurs = new List<NonTerminal>(); - список всех нетерминалов, входящих циклически
public string[] GrammarText; - текст грамматики
private NonTerminal mMainSymbol; - главный нетерминал (стартовый)
public SysTransductor SysTrans = new SysTransductor();
public ListTrans ListTrans = new ListTrans();
public List<GrammarSyntaxException> SyntaxErrors = new List<GrammarSyntaxException>();
public string LexerDebugText;
//public DictionaryDerivation RuleProtocol;
private List<string> mMainSymbolCandidats; - кандидаты на роль главного нетерминала

public static SpecificGraphBuilder SpecGraphBuilder;
public static GraphBuilder GraphBuilder;

public tGraph GrammarGraph;

Переменные для создания и построения графа грамматики

Свойство
public NonTerminal MainSymbol
{
	get { return mMainSymbol; }
}
позволяет вывести главный символ грамматики

Два конструктора:
public Grammar(StreamReader aStream) - получает на вход объект класса StreamReader
public Grammar(string[] aGrammarText) - получает на вход массив строк текста грамматики

Функции ParseInit, ParseFinish, FromText, FromTextFile - вспомогательные функции, использующиеся для  работы с текстовыми файлами, в которых записана грамматика

Функция ToString - строковое представление грамматики

private void FindMainSymbol() - поиск главного символа в грамматике

public void FindCycles() - Определяет циклические символы и альтернативы

public void BuildGrammarGraph() - Строит граф грамматики. Для наглядного отображения

public void DrawGrammarGraph() - Рисует граф грамматики. Для наглядного отображения

public void DrawAnyGraph(tGraph aGraph) - Вспомогательная функция, чтобы рисовать произвольный граф, например граф циклов, в основном, для отладки