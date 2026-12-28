private void RunQuery()
{
    try
    {
        int index = _queryBox.SelectedIndex;
        DataTable table;

        switch (index)
        {
            case 0:
                table = _store.SavedSelect(
                    "Q01_Departments_Office50");
                break;

            case 1:
                table = _store.SavedSelect(
                    "Q02_StaffUnits_Salary3000_5000");
                break;

            case 2:
                table = _store.SavedSelect(
                    "Q03_StaffUnits_EngineerTechnician");
                break;

            case 3:
                if (string.IsNullOrWhiteSpace(_parameterOne.Text))
                {
                    ShowError("Введите название должности.");
                    return;
                }

                table = _store.SavedSelect(
                    "Q04_StaffUnits_ByTitle",
                    _parameterOne.Text.Trim().ToLowerInvariant());
                break;

            case 4:
                if (!double.TryParse(
                        _parameterOne.Text,
                        NumberStyles.Float,
                        CultureInfo.CurrentCulture,
                        out double low) ||
                    !double.TryParse(
                        _parameterTwo.Text,
                        NumberStyles.Float,
                        CultureInfo.CurrentCulture,
                        out double high) ||
                    low > high || low < 0 || high > 100)
                {
                    ShowError("Введите корректный диапазон от 0 до 100.");
                    return;
                }

                table = _store.SavedSelect(
                    "Q05_Departments_Workshop_Range",
                    low,
                    high);
                break;

            case 5:
                table = _store.SavedSelect(
                    "Q06_Distribution_Salary");
                break;

            case 6:
                table = _store.SavedSelect(
                    "Q07_AvgSalaryByTitle");
                break;

            case 7:
                table = _store.SavedSelect(
                    "Q08_BonusByDepartmentType");
                break;

            case 8:
                if (!Confirm(
                    "Создать таблицу подразделений типа «цех»?"))
                    return;

                _store.ExecuteSaved(
                    "Q09_Create_Departments_Workshops");

                table = _store.SavedSelect(
                    "Q09_Result_Departments_Workshops");
                break;

            case 9:
                if (!Confirm(
                    "Создать копию таблицы штатных единиц?"))
                    return;

                _store.ExecuteSaved(
                    "Q10_Create_StaffUnits_Copy");

                table = _store.SavedSelect(
                    "Q10_Result_StaffUnits_Copy");
                break;

            case 10:
                if (!Confirm(
                    "Удалить записи с надбавкой выше 50%?"))
                    return;

                int deleted = _store.ExecuteSaved(
                    "Q11_Delete_CopyBonusAbove50");

                table = _store.SavedSelect(
                    "Q10_Result_StaffUnits_Copy");

                _status.Text =
                    $"Запрос 11 выполнен · удалено строк: {deleted}";
                break;

            case 11:
                if (!Confirm(
                    "Повысить оклады бухгалтеров на 20%?"))
                    return;

                int changed = _store.ExecuteSaved(
                    "Q12_Raise_Accountants20");

                table = _store.SavedSelect(
                    "Q10_Result_StaffUnits_Copy");

                _status.Text =
                    $"Запрос 12 выполнен · изменено строк: {changed}";
                break;

            default:
                return;
        }

        _resultsGrid.DataSource = table;

        if (index < 10)
        {
            _status.Text =
                $"Запрос {index + 1} выполнен · строк: {table.Rows.Count}";
        }

        _tabs.SelectedIndex = 4;
    }
    catch (Exception ex)
    {
        ShowError(
            "Не удалось выполнить запрос.\n" +
            ex.Message);
    }
}
